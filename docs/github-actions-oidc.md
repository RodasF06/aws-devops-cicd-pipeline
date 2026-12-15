# Autenticación de GitHub Actions con AWS mediante OIDC

## 1. Introducción

El proyecto utiliza **OpenID Connect (OIDC)** para autenticar los workflows de GitHub Actions con AWS mediante roles de IAM.

Este mecanismo permite que GitHub Actions obtenga credenciales temporales para acceder a los servicios de AWS, sin almacenar claves de acceso permanentes (`AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY`) en el repositorio.

La integración utiliza:

- GitHub Actions como proveedor de identidad.
- AWS IAM como sistema de administración de identidades y permisos.
- Un proveedor OIDC registrado en AWS.
- Roles IAM con políticas de confianza restringidas al repositorio autorizado.

## 2. Arquitectura de autenticación

El flujo de autenticación funciona de la siguiente manera:

1. Se inicia un workflow de GitHub Actions.
2. GitHub genera un token de identidad OIDC para el job autorizado.
3. El workflow utiliza ese token para solicitar credenciales temporales a AWS STS.
4. AWS valida el proveedor OIDC, la audiencia y las condiciones de la política de confianza del rol.
5. Si las condiciones se cumplen, AWS permite asumir el rol IAM solicitado.
6. GitHub Actions recibe credenciales temporales y puede ejecutar las operaciones autorizadas.

El acceso depende tanto de la política de confianza del rol como de los permisos IAM asociados a ese rol.

## 3. Proveedor OIDC en AWS

El proveedor de identidad OIDC registrado en AWS utiliza la siguiente configuración:

| Parámetro | Valor |
|---|---|
| Proveedor | GitHub Actions |
| URL del proveedor | `https://token.actions.githubusercontent.com` |
| Audiencia | `sts.amazonaws.com` |
| Protocolo | OpenID Connect |

La audiencia `sts.amazonaws.com` identifica a AWS Security Token Service como destinatario del token utilizado para solicitar credenciales temporales.

## 4. Política de confianza IAM

Los roles utilizados por el proyecto tienen políticas de confianza que restringen qué identidad de GitHub puede asumirlos.

La condición principal limita el acceso al repositorio:

```text
repo:RodasF06/CI-CD-Pipelines:ref:refs/heads/main
```

Esto restringe la federación al repositorio `RodasF06/CI-CD-Pipelines` y a su rama `main`.

La audiencia también debe coincidir con:

```text
sts.amazonaws.com
```

Esta restricción evita que cualquier repositorio de GitHub pueda asumir los roles del proyecto únicamente por conocer su ARN.

La política de confianza controla quién puede asumir un rol. Los permisos asociados al rol determinan qué operaciones puede realizar una vez autenticado.

## 5. Roles IAM utilizados

El proyecto utiliza roles diferenciados para separar las responsabilidades de infraestructura y construcción de imágenes.

| Rol IAM | Variable de GitHub | Responsabilidad |
|---|---|---|
| `terraform-packer-network` | `AWS_ROLE_ARN_TERRAFORM` | Administrar la red de construcción y consultar el estado remoto de Terraform. |
| `packer-ami` | `AWS_ROLE_ARN` | Autenticarse con AWS y ejecutar la construcción de la Golden AMI. |

Los ARN de ambos roles se almacenan como variables del repositorio de GitHub.

No es necesario almacenar claves de acceso permanentes.

### 5.1. Rol Terraform

El rol `terraform-packer-network` se utiliza en el workflow:

```text
.github/workflows/terraform-packer-network.yml
```

Permite que Terraform administre la infraestructura dedicada a Packer y acceda al backend remoto de Amazon S3.

También se utiliza en el workflow de Packer para inicializar Terraform, consultar el estado remoto y recuperar los outputs de la red.

### 5.2. Rol Packer

El rol `packer-ami` se utiliza en:

```text
.github/workflows/packer.yml
```

Se emplea para verificar la identidad AWS y ejecutar la construcción de la Golden AMI mediante Packer.

El workflow cambia de rol después de consultar la infraestructura con el rol de Terraform.

## 6. Configuración en GitHub

Los ARN de los roles IAM se almacenan como variables del repositorio.

Ruta de configuración:

**GitHub → Repositorio → Settings → Secrets and variables → Actions → Variables**

Variables requeridas:

| Nombre | Contenido |
|---|---|
| `AWS_ROLE_ARN_TERRAFORM` | ARN del rol `terraform-packer-network`. |
| `AWS_ROLE_ARN` | ARN del rol `packer-ami`. |

Estas variables contienen identificadores de roles, no credenciales secretas.

Los workflows también definen los permisos necesarios para solicitar el token OIDC.

```yaml
permissions:
  contents: read
  id-token: write
```

- `contents: read`: permite acceder al contenido del repositorio.
- `id-token: write`: permite solicitar un token de identidad OIDC.

El permiso `id-token: write` es indispensable para la federación con AWS.

## 7. Implementación en GitHub Actions

El proyecto utiliza la acción oficial `aws-actions/configure-aws-credentials` para intercambiar el token OIDC por credenciales temporales.

Ejemplo representativo:

```yaml
- name: Configurar credenciales AWS mediante OIDC
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ vars.AWS_ROLE_ARN_TERRAFORM }}
    aws-region: us-east-1
    role-session-name: GitHubActions-Terraform-Network
```

Para el proceso de construcción de Golden AMI se utiliza el rol de Packer:

```yaml
- name: Configurar credenciales AWS para Packer
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ vars.AWS_ROLE_ARN }}
    aws-region: us-east-1
    role-session-name: GitHubActions-Packer-AMI
```

Los nombres de sesión permiten identificar las sesiones temporales en los registros de AWS.

## 8. Flujo OIDC según cada workflow

### Terraform - Packer Network

Archivo:

```text
.github/workflows/terraform-packer-network.yml
```

El workflow utiliza el rol `terraform-packer-network` para:

1. Autenticarse mediante OIDC.
2. Verificar la identidad con `aws sts get-caller-identity`.
3. Inicializar Terraform.
4. Generar y revisar planes.
5. Aplicar o destruir infraestructura según la opción seleccionada.

Las operaciones de aplicación y destrucción requieren una selección explícita en el workflow.

### Packer - Golden AMI

Archivo:

```text
.github/workflows/packer.yml
```

El workflow utiliza dos roles en distintas etapas:

**Primera etapa: rol Terraform**

- Asume `terraform-packer-network`.
- Inicializa el backend remoto S3.
- Consulta el estado de Terraform.
- Recupera los outputs `packer_vpc_id` y `packer_public_subnet_id`.
- Valida los identificadores obtenidos.

**Segunda etapa: rol Packer**

- Asume `packer-ami`.
- Verifica la identidad mediante AWS STS.
- Ejecuta la construcción de la Golden AMI cuando se selecciona la modalidad `build`.

Las modalidades `validate_only` e `integration_check` permiten realizar verificaciones sin construir una AMI.

El workflow `terraform.yml` no necesita autenticación AWS porque únicamente valida Terraform y construye localmente la imagen Docker.

## 9. Verificación de identidad

Los workflows utilizan el siguiente comando para comprobar la identidad asumida:

```powershell
aws sts get-caller-identity
```

La respuesta permite verificar:

- Identificador de cuenta AWS.
- ARN de la identidad autenticada.
- Identificador de usuario asociado a la sesión.

Durante las pruebas del proyecto se verificó exitosamente la asunción de ambos roles mediante GitHub Actions.

Las sesiones observadas correspondieron a los roles de Terraform y Packer configurados para el proyecto.

## 10. Beneficios de seguridad

La implementación de OIDC aporta las siguientes ventajas:

- Evita almacenar Access Keys permanentes en GitHub.
- Utiliza credenciales temporales emitidas por AWS STS.
- Permite restringir el acceso mediante condiciones de confianza.
- Separa responsabilidades utilizando distintos roles IAM.
- Facilita la auditoría de las sesiones mediante nombres de sesión.
- Reduce los riesgos asociados a la exposición o rotación de credenciales permanentes.

La seguridad final depende también de mantener políticas IAM con permisos mínimos y políticas de confianza correctamente restringidas.

## 11. Consideraciones operativas

Antes de ejecutar los workflows, verificar:

- Que el proveedor OIDC de GitHub esté registrado en AWS.
- Que la audiencia configurada sea `sts.amazonaws.com`.
- Que las políticas de confianza permitan el repositorio y la rama correspondientes.
- Que las variables `AWS_ROLE_ARN_TERRAFORM` y `AWS_ROLE_ARN` estén configuradas en GitHub.
- Que los roles tengan los permisos necesarios para las operaciones solicitadas.
- Que el workflow tenga habilitado `id-token: write`.

No se deben agregar Access Keys permanentes al código, al repositorio ni a los archivos de configuración de Terraform.

---

**Fin del documento de autenticación OIDC.**