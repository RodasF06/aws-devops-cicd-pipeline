# Deployment and Cleanup

## 1. Objetivo

Este documento describe el flujo de despliegue de la aplicación, la relación entre los distintos componentes del proyecto y el procedimiento de limpieza de los recursos utilizados en AWS.

También identifica las funcionalidades implementadas y las que todavía requieren integración para completar un pipeline CI/CD de extremo a extremo.

## 2. Aplicación

La aplicación se encuentra en:

`app/`

Está compuesta por:

- `Dockerfile`: define la imagen basada en `nginx:alpine`.
- `index.html`: contiene una página web estática de presentación del proyecto.

La imagen Docker se construye utilizando el siguiente comando:

```powershell
docker build -t cicd-project-app:test ./app
```

Este proceso permite validar que el Dockerfile y los archivos de la aplicación sean compatibles.

## 3. Flujo de CI

El workflow responsable de la validación es:

`.github/workflows/terraform.yml`

Se ejecuta automáticamente ante:

- Push a la rama `main`.
- Pull Requests.

Incluye dos trabajos:

### Terraform

Ejecuta las siguientes comprobaciones sobre `terraform-local`:

1. Inicialización de Terraform sin backend remoto.
2. Formateo mediante `terraform fmt -check -recursive`.
3. Validación mediante `terraform validate`.

### Docker

Construye localmente la imagen de la aplicación:

`cicd-project-app:test`

Este trabajo comprueba que la imagen pueda construirse correctamente.

**Importante:** el workflow actual no realiza un `terraform apply`, no publica imágenes en ECR y tampoco despliega la aplicación en EC2.

## 4. Flujo de infraestructura y Golden AMI

La infraestructura necesaria para construir la Golden AMI se administra mediante dos workflows independientes.

### Terraform - Packer Network

`.github/workflows/terraform-packer-network.yml`

Permite crear y destruir la VPC, subnet pública, Internet Gateway y tabla de rutas mediante operaciones manuales.

El estado se conserva en S3.

### Packer - Golden AMI

`.github/workflows/packer.yml`

Permite validar la configuración, comprobar la integración con AWS y construir la Golden AMI.

Durante la construcción se utiliza una instancia EC2 temporal para instalar Docker y AWS CLI.

La imagen resultante puede utilizarse como base para futuras instancias EC2.

## 5. Flujo de despliegue previsto

La arquitectura contempla una instancia EC2 en una subnet privada que utiliza la Golden AMI y ejecuta la aplicación Docker.

El módulo `terraform-local` incluye los recursos necesarios para preparar ese escenario:

- VPC y subnets pública y privada.
- ECR para almacenar imágenes Docker.
- IAM Role e Instance Profile para EC2.
- Security Groups.
- VPC Endpoints para acceder a servicios AWS.
- Parámetros de configuración en SSM Parameter Store.
- CloudWatch Logs.

El User Data de EC2 está preparado para:

1. Iniciar Docker.
2. Obtener el identificador de cuenta AWS mediante STS.
3. Consultar el parámetro `APP_ENV` en SSM Parameter Store.
4. Autenticarse en ECR.
5. Descargar la imagen `mi-app-repo:latest`.
6. Ejecutar el contenedor `web-app-container`.
7. Enviar los logs del contenedor a CloudWatch Logs mediante el driver `awslogs`.

Docker y AWS CLI ya están incluidos en la Golden AMI, por lo que el User Data no necesita instalarlos nuevamente.

### Limitaciones actuales

El despliegue completo todavía no está implementado.

En particular:

- No existe un workflow que publique automáticamente la imagen en ECR.
- El User Data presupone que `mi-app-repo:latest` ya está disponible.
- La instancia EC2 está deshabilitada por defecto mediante `deploy_ec2 = false`.
- El Security Group `web_sg` no tiene reglas de ingreso.
- No se encuentra implementada la exposición de la aplicación mediante un Load Balancer u otro mecanismo de acceso.

Por lo tanto, no debe considerarse que la aplicación esté actualmente desplegada y accesible desde Internet.

## 6. Limpieza de recursos AWS

La limpieza es importante para evitar costos innecesarios en una cuenta AWS real.

Los recursos temporales deben eliminarse una vez finalizadas las pruebas.

### Infraestructura de Packer

La limpieza realizada después de construir la Golden AMI incluyó:

- Terminación de las instancias EC2 temporales.
- Desregistro de la Golden AMI.
- Eliminación del snapshot asociado.
- Destrucción de la VPC de Packer.
- Eliminación de la subnet, Internet Gateway y tabla de rutas correspondientes.

### Recursos que deben conservarse

Los siguientes componentes se mantienen para reutilizarlos en futuras ejecuciones y proyectos:

- Bucket S3 `tfstate-cicd-pipeline-proyecto-01`.
- Proveedor IAM OIDC de GitHub Actions.
- Rol IAM `terraform-packer-network`.
- Rol IAM `packer-ami`.

**Advertencia:** no eliminar estos recursos durante una limpieza ordinaria. El bucket contiene el estado remoto de Terraform y los roles permiten que GitHub Actions se autentique en AWS.

### Terraform Local

Antes de ejecutar una destrucción de recursos administrados por `terraform-local`, es necesario revisar el plan y confirmar qué recursos se eliminarán.

No se debe asumir que todos los recursos de este módulo están activos en AWS ni ejecutar una destrucción sin verificar previamente el estado.

## 7. Buenas prácticas operativas

Para operar el proyecto de forma segura:

1. Utilizar GitHub Actions OIDC en lugar de credenciales permanentes.
2. Revisar los planes de Terraform antes de aplicar o destruir infraestructura.
3. Mantener el estado remoto de Terraform en S3.
4. Conservar los archivos `.terraform.lock.hcl`.
5. No subir archivos `.tfstate`, `.tfvars` con información sensible ni credenciales al repositorio.
6. Eliminar las AMI y snapshots que ya no sean necesarios.
7. Verificar los recursos activos en AWS después de cada ejecución.
8. Mantener separados los módulos de infraestructura y construcción de imágenes.

## 8. Estado general del proyecto

| Componente | Estado |
|---|---|
| Aplicación Docker | Implementada |
| CI de Terraform | Implementado |
| Build Docker en CI | Implementado |
| Autenticación OIDC | Implementada y probada |
| Backend remoto S3 | Configurado y utilizado |
| Red para Packer | Aplicada y posteriormente destruida |
| Golden AMI | Construida exitosamente y posteriormente eliminada |
| User Data para EC2 | Implementado |
| Integración con ECR | Parcial |
| Despliegue automático en EC2 | Pendiente |
| Acceso HTTP a la aplicación | Pendiente |

## 9. Conclusión

El proyecto implementa y prueba distintos componentes de una arquitectura DevOps sobre AWS:

- Infraestructura como código con Terraform.
- Construcción de imágenes personalizadas con Packer.
- Automatización mediante GitHub Actions.
- Autenticación segura mediante IAM OIDC.
- Almacenamiento remoto del estado de Terraform en S3.
- Containerización de aplicaciones con Docker.
- Integración con servicios AWS como ECR, SSM y CloudWatch.

La construcción de la Golden AMI y la integración con AWS fueron probadas exitosamente en una cuenta real.

El siguiente paso para completar el flujo CI/CD será automatizar la publicación de la imagen Docker en ECR y conectar ese proceso con el despliegue de la aplicación en EC2.