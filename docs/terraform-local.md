# Infraestructura de ejecución con Terraform

## 1. Introducción

El módulo `terraform-local` define la infraestructura de AWS destinada a ejecutar una aplicación web contenerizada mediante Docker y Nginx.

La configuración utiliza Terraform como herramienta de Infrastructure as Code (IaC) y contempla servicios de red, cómputo, almacenamiento de imágenes, administración de permisos y centralización de logs.

A diferencia del módulo `terraform-packer-network`, este módulo utiliza el backend local predeterminado de Terraform.

## 2. Requisitos y configuración

Archivo principal: `terraform-local/main.tf`.

La configuración establece:

- Versión mínima de Terraform: `1.14.8`.
- Proveedor: `hashicorp/aws`.
- Restricción de versión del proveedor: `~> 6.42`.
- Región predeterminada: `us-east-1`.

El módulo no declara un bloque `backend`, por lo que Terraform utiliza el backend local.

El archivo `.terraform.lock.hcl` registra la selección del proveedor y sus verificaciones de integridad.

## 3. Variables de configuración

Archivo: `terraform-local/variables.tf`.

| Variable | Tipo | Valor predeterminado | Descripción |
|---|---|---|---|
| `region` | string | `us-east-1` | Región de AWS. |
| `cidr_block` | string | `10.0.0.0/16` | CIDR principal de la VPC. |
| `public_cidr_block` | string | Sin valor predeterminado | CIDR de la subred pública. |
| `deploy_ec2` | bool | `false` | Habilita o deshabilita la creación de EC2. |
| `ami_id` | string | `null` | Identificador de la AMI que utilizará EC2. |

La variable `deploy_ec2` permite controlar la creación de la instancia sin modificar los recursos de red.

Cuando se habilita, `ami_id` debe contener un identificador válido de una AMI de AWS.

La configuración incluye una precondición para impedir la creación de EC2 cuando no se proporciona un ID de AMI válido.

## 4. Infraestructura de red

Archivo: `terraform-local/vpc.tf`.

### 4.1. VPC

Se crea una VPC denominada `vpc-cicd-project` con el bloque CIDR definido mediante `var.cidr_block`.

Se habilitan:

- DNS Support.
- DNS Hostnames.

Estas opciones permiten utilizar resolución DNS dentro de la VPC y nombres DNS públicos para las instancias cuando corresponda.

### 4.2. Internet Gateway

Se crea un Internet Gateway asociado a la VPC.

Este recurso proporciona conectividad hacia Internet a los recursos que tengan una dirección IP pública y una ruta correspondiente.

### 4.3. Subred pública

La subred pública utiliza `var.public_cidr_block` y se encuentra en `us-east-1a`.

Características:

- Asignación automática de direcciones IPv4 públicas habilitada.
- Asociada a una tabla de rutas pública.
- Ruta predeterminada `0.0.0.0/0` hacia el Internet Gateway.

### 4.4. Subred privada

La subred privada utiliza el CIDR:

```text
10.0.2.0/24
```

Se encuentra en `us-east-1a` y no asigna automáticamente direcciones IP públicas.

Su tabla de rutas no contiene una ruta predeterminada hacia Internet.

No existe un NAT Gateway configurado en este módulo.

Por lo tanto, los recursos de esta subred no disponen de salida general a Internet mediante la configuración actual.

## 5. VPC Endpoints

El módulo configura endpoints de VPC para permitir que los recursos privados accedan a determinados servicios de AWS sin necesitar conectividad general a Internet.

### 5.1. Gateway Endpoint

| Servicio | Función |
|---|---|
| Amazon S3 | Permite acceder a S3 desde la VPC mediante un Gateway Endpoint. |

Este endpoint se asocia a la tabla de rutas privada.

### 5.2. Interface Endpoints

Los siguientes endpoints se crean en la subred privada:

| Servicio | Función |
|---|---|
| ECR API | Acceso a la API de Amazon ECR. |
| ECR DKR | Acceso al registro Docker de Amazon ECR. |
| SSM | Comunicación con AWS Systems Manager. |
| SSM Messages | Canal de comunicación de Systems Manager. |
| EC2 Messages | Comunicación relacionada con EC2 y Systems Manager. |
| CloudWatch Logs | Envío de registros a CloudWatch Logs. |
| STS | Solicitud de credenciales y operaciones de AWS Security Token Service. |

Los endpoints Interface utilizan:

- Private DNS habilitado.
- Un Security Group dedicado.
- Reglas de ingreso HTTPS desde el Security Group de la instancia EC2.

Estos endpoints permiten acceder a los servicios AWS especificados, pero no sustituyen una conexión general a Internet.

## 6. Amazon ECR

Archivo: `terraform-local/compute.tf`.

Se crea un repositorio privado de Amazon Elastic Container Registry:

```text
mi-app-repo
```

Características:

- Etiquetas de imágenes mutables (`MUTABLE`).
- Escaneo de imágenes habilitado al realizar un push (`scan_on_push = true`).

El repositorio almacena las imágenes Docker que posteriormente pueden ser descargadas por las instancias EC2.

La configuración de infraestructura contempla la utilización de la etiqueta `latest`.

**Importante:** el workflow actual de CI construye la imagen Docker localmente, pero no realiza el push a ECR. La publicación de imágenes requiere un proceso adicional que todavía no está automatizado.

## 7. Amazon EC2

Archivo: `terraform-local/compute.tf`.

La instancia EC2 se crea de forma opcional mediante:

```hcl
count = var.deploy_ec2 ? 1 : 0
```

Cuando `deploy_ec2 = false`, no se crea ninguna instancia.

Cuando `deploy_ec2 = true`, la configuración contempla:

| Parámetro | Configuración |
|---|---|
| Tipo de instancia | `t2.micro` |
| AMI | `var.ami_id` |
| Subred | Privada |
| Security Group | `web_sg` |
| IAM Instance Profile | `ec2_ecr_profile_v2` |

La instancia utiliza una Golden AMI proporcionada mediante la variable `ami_id`.

### 7.1. User Data

La instancia ejecuta un script de inicialización que realiza las siguientes operaciones:

1. Inicia el servicio Docker, ya instalado en la Golden AMI.
2. Obtiene el identificador de cuenta AWS mediante STS.
3. Construye la URL del registro privado de ECR.
4. Recupera el parámetro `/cicd-project/dev/APP_ENV` desde Systems Manager Parameter Store.
5. Se autentica contra Amazon ECR.
6. Intenta descargar la imagen `mi-app-repo:latest`, con reintentos ante errores de autenticación.
7. Ejecuta el contenedor Docker.
8. Configura el envío de logs a CloudWatch mediante el driver `awslogs`.

El contenedor utiliza:

- Nombre: `web-app-container`.
- Puerto: `80`.
- Variable de entorno: `APP_ENV`.
- Grupo de logs: `/aws/ec2/cicd-project-app`.

Docker ya se encuentra instalado en la Golden AMI, por lo que User Data no necesita instalarlo nuevamente.

## 8. Seguridad e IAM

Archivo: `terraform-local/security.tf`.

### 8.1. Security Group de EC2

El recurso `web_sg` se asocia a la instancia EC2.

Características:

- No tiene reglas de ingreso configuradas.
- Permite tráfico de salida hacia `0.0.0.0/0`.

La ausencia de reglas de ingreso significa que el puerto 80 del contenedor no está accesible desde otras redes mediante esta configuración.

La exposición de la aplicación requiere definir posteriormente un mecanismo de acceso apropiado.

### 8.2. Security Group de VPC Endpoints

El recurso `vpc_endpoints` permite:

- Tráfico entrante TCP/443 desde `web_sg`.
- Tráfico saliente hacia `0.0.0.0/0`.

Esto permite que la instancia EC2 se comunique con los endpoints Interface mediante HTTPS.

### 8.3. IAM Role

Se crea el rol:

```text
ec2_ecr_readonly_role_v2
```

Su política de confianza permite que el servicio EC2 asuma el rol.

Se adjuntan las siguientes políticas administradas por AWS:

- `AmazonEC2ContainerRegistryReadOnly`.
- `AmazonSSMManagedInstanceCore`.

Además, se crean políticas personalizadas para permitir:

- Lectura de parámetros de Systems Manager.
- Escritura de logs en CloudWatch Logs.

### 8.4. IAM Instance Profile

Se crea el Instance Profile:

```text
ec2_ecr_profile_v2
```

Este perfil asocia el rol IAM a la instancia EC2 y permite que los servicios AWS obtengan credenciales temporales mediante el mecanismo de roles de instancia.

No es necesario almacenar claves AWS en User Data ni en los archivos Terraform.

## 9. AWS Systems Manager Parameter Store

Archivo: `terraform-local/ssm.tf`.

Se crea el parámetro:

```text
/cicd-project/dev/APP_ENV
```

Configuración:

| Propiedad | Valor |
|---|---|
| Tipo | `String` |
| Valor | `production-low-cost` |
| Servicio | AWS Systems Manager Parameter Store |

El parámetro almacena configuración de aplicación no sensible.

No se trata de un secreto ni utiliza el tipo `SecureString`.

La instancia obtiene su valor durante la ejecución de User Data mediante AWS CLI.

## 10. Amazon CloudWatch Logs

Archivo: `terraform-local/cloudwatch.tf`.

Se crea el grupo de logs:

```text
/aws/ec2/cicd-project-app
```

Configuración:

- Retención: siete días.
- Servicio: Amazon CloudWatch Logs.
- Uso: centralización de los registros generados por el contenedor Docker.

El contenedor utiliza el driver `awslogs` para enviar sus registros al grupo correspondiente.

La configuración utiliza permisos IAM específicos para crear streams y enviar eventos de logs.

No se configura un agente CloudWatch adicional en la instancia.

## 11. Outputs

Archivo: `terraform-local/outputs.tf`.

El módulo expone los siguientes outputs:

| Output | Descripción |
|---|---|
| `private_ip` | Dirección IP privada de la instancia EC2, o `null` cuando no se crea. |
| `ecr_repository_url` | URL del repositorio privado de Amazon ECR. |

El output `private_ip` utiliza `try()` para evitar errores cuando la instancia no existe.

## 12. Ejecución y validación

Desde la raíz del repositorio, ejecutar:

### Inicializar Terraform

```powershell
terraform -chdir=terraform-local init
```

### Validar formato

```powershell
terraform -chdir=terraform-local fmt -check -recursive
```

### Validar configuración

```powershell
terraform -chdir=terraform-local validate
```

### Generar un plan

```powershell
terraform -chdir=terraform-local plan `
  -var="public_cidr_block=10.0.1.0/24"
```

La variable `public_cidr_block` es obligatoria y debe recibir un rango compatible con la VPC.

Para evaluar la creación de EC2 se deben proporcionar también `deploy_ec2=true` y un `ami_id` válido.

Antes de aplicar cualquier cambio, revisar cuidadosamente el plan y los recursos que serán creados, modificados o eliminados.

**Nota:** el workflow `terraform.yml` ejecuta validaciones con `terraform init -backend=false`, pero no realiza `terraform apply` sobre este módulo.

## 13. Consideraciones de seguridad y mejoras futuras

La configuración implementa segmentación de red, roles IAM y endpoints privados. Sin embargo, existen aspectos que deben considerarse antes de utilizar la infraestructura en un entorno productivo:

- Definir reglas de ingreso apropiadas si se necesita acceder a la aplicación.
- Automatizar la publicación de imágenes Docker en ECR.
- Revisar el alcance de las políticas IAM personalizadas y reducir permisos cuando corresponda.
- Evaluar la necesidad de múltiples Availability Zones.
- Definir una estrategia de acceso administrativo mediante Systems Manager.
- Revisar las reglas de salida de los Security Groups.
- Evaluar mecanismos de disponibilidad y exposición controlada del servicio.

La configuración actual representa una infraestructura de laboratorio y portfolio, no una arquitectura productiva de alta disponibilidad.

---

**Fin del documento de Terraform Local.**