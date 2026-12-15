# Arquitectura del proyecto

## 1. Introducción

El proyecto implementa una arquitectura de infraestructura y automatización en AWS basada en Infrastructure as Code (IaC), integración continua y construcción de imágenes personalizadas.

Las principales tecnologías utilizadas son:

- Terraform para aprovisionamiento de infraestructura.
- Packer para construcción de Golden AMI.
- Docker para contenerización.
- GitHub Actions para automatización.
- AWS IAM y OpenID Connect para autenticación segura.

La arquitectura se divide en dos módulos de Terraform independientes, cada uno con una responsabilidad específica.

## 2. Vista general

El proyecto contempla dos entornos de infraestructura:

1. **Infraestructura de construcción:** red temporal utilizada por Packer para generar una Golden AMI.
2. **Infraestructura de ejecución:** red y servicios AWS destinados a alojar la aplicación contenerizada.

Estos entornos son independientes y no deben confundirse.

## 3. Infraestructura de construcción: Packer Network

El módulo `terraform-packer-network` administra la infraestructura necesaria para construir la Golden AMI.

### Recursos

| Recurso | Configuración |
|---|---|
| VPC | `10.20.0.0/16` |
| Internet Gateway | Conectado a la VPC |
| Subred pública | `10.20.1.0/24` |
| Availability Zone | `us-east-1a` |
| Tabla de rutas | Ruta predeterminada hacia Internet Gateway |
| Asociación de rutas | Vincula la subred pública con su tabla de rutas |

La subred permite que la instancia temporal de Packer tenga conectividad a Internet para descargar e instalar las herramientas necesarias.

### Flujo de construcción

1. GitHub Actions inicia el workflow de Packer.
2. El workflow asume el rol IAM de Terraform mediante OIDC.
3. Terraform inicializa el backend remoto de Amazon S3.
4. Se consultan los outputs de la infraestructura de red.
5. Packer recibe los identificadores de la VPC y la subred.
6. Packer utiliza su rol IAM para autenticarse con AWS.
7. Se lanza una instancia EC2 temporal.
8. Se instala Docker y AWS CLI v2.
9. Se genera la Golden AMI y su snapshot.
10. Packer produce `packer-manifest.json`, que se publica como artifact de GitHub Actions.

El Security Group temporal necesario para la conexión SSH es administrado por Packer. No existe una definición de Security Group en `terraform-packer-network/security.tf`, que actualmente está vacío.

## 4. Infraestructura de ejecución: Terraform Local

El módulo `terraform-local` define los recursos destinados al funcionamiento de la aplicación.

A diferencia de `terraform-packer-network`, este módulo utiliza el backend local predeterminado de Terraform porque no declara un backend remoto.

### Topología de red

La VPC utiliza el bloque CIDR `10.0.0.0/16` y contempla dos subredes:

| Subred | CIDR | Características |
|---|---|---|
| Pública | Variable `public_cidr_block` | Asignación automática de IP pública habilitada |
| Privada | `10.0.2.0/24` | Sin asignación automática de IP pública |

Ambas subredes se encuentran configuradas en `us-east-1a`.

La subred pública dispone de una tabla de rutas con salida mediante Internet Gateway.

La tabla de rutas privada no contiene una ruta predeterminada hacia Internet y no existe un NAT Gateway configurado.

### VPC Endpoints

Para permitir que los recursos privados accedan a determinados servicios de AWS sin necesitar una salida general a Internet, se definen los siguientes endpoints:

| Tipo | Servicio |
|---|---|
| Gateway | Amazon S3 |
| Interface | Amazon ECR API |
| Interface | Amazon ECR DKR |
| Interface | AWS Systems Manager |
| Interface | SSM Messages |
| Interface | EC2 Messages |
| Interface | CloudWatch Logs |
| Interface | AWS STS |

Los endpoints Interface utilizan DNS privado y se ubican en la subred privada.

Estos endpoints proporcionan conectividad con los servicios AWS indicados, pero no representan una conexión general a Internet.

### Servicios de ejecución

La infraestructura contempla:

- Amazon ECR para almacenar imágenes Docker.
- Amazon EC2 para ejecutar la aplicación.
- IAM Instance Profile para proporcionar permisos a la instancia.
- Systems Manager Parameter Store para almacenar parámetros de configuración.
- CloudWatch Logs para centralizar los registros del contenedor.

La creación de EC2 es opcional y está controlada por la variable `deploy_ec2`, cuyo valor predeterminado es `false`.

Cuando se habilita, la instancia utiliza una AMI suministrada mediante la variable `ami_id`.

## 5. Golden AMI

Packer construye una imagen personalizada basada en Amazon Linux 2023.

La imagen incluye:

- Docker.
- AWS CLI versión 2.
- Actualizaciones del sistema operativo.
- Docker habilitado para futuros arranques.

La instancia EC2 creada por Packer es temporal. Una vez finalizado el proceso, se genera una AMI que puede utilizarse posteriormente para lanzar instancias.

La imagen incorpora las herramientas necesarias para que la instancia de ejecución no tenga que instalar Docker durante su inicialización.

## 6. Aplicación contenerizada

La aplicación consiste en una página HTML estática servida mediante Nginx.

El Dockerfile utiliza `nginx:alpine` como imagen base y copia `index.html` al directorio público del servidor.

El flujo previsto de ejecución es:

1. Construcción de la imagen Docker.
2. Publicación de la imagen en Amazon ECR.
3. Descarga de la imagen por parte de EC2.
4. Inicio del contenedor mediante Docker.
5. Envío de logs a CloudWatch.

La construcción local de la imagen está implementada en el workflow de CI. La publicación automática en ECR todavía requiere integración.

La configuración de EC2 contempla la descarga de la etiqueta `latest`, por lo que esa imagen debe existir previamente en el repositorio.

Además, el Security Group de la instancia no tiene reglas de ingreso configuradas. Por lo tanto, el servicio HTTP no está expuesto públicamente en la configuración actual.

## 7. Automatización y autenticación

GitHub Actions administra tres workflows:

| Workflow | Responsabilidad |
|---|---|
| `terraform.yml` | Validación de Terraform y construcción de la imagen Docker |
| `terraform-packer-network.yml` | Administración manual de la infraestructura de construcción |
| `packer.yml` | Validación, integración y construcción de Golden AMI |

La autenticación con AWS se realiza mediante OpenID Connect.

GitHub Actions asume roles IAM diferenciados según la operación:

- Rol de Terraform para consultar y administrar la infraestructura de Packer.
- Rol de Packer para validar la identidad AWS y construir la AMI.

Las políticas de confianza de IAM restringen la federación al repositorio y la rama autorizados.

No se utilizan claves de acceso permanentes de AWS almacenadas en el repositorio.

## 8. Gestión del estado de Terraform

Los dos módulos utilizan estrategias diferentes:

| Módulo | Backend | Ubicación del estado |
|---|---|---|
| `terraform-packer-network` | S3 | `terraform-packer-network/terraform.tfstate` |
| `terraform-local` | Local | Archivo de estado local de Terraform |

El módulo de red utiliza el bucket `tfstate-cicd-pipeline-proyecto-01`, cifrado habilitado y locking mediante `use_lockfile`.

Esto permite que GitHub Actions consulte los outputs de la infraestructura y los utilice durante la construcción de la Golden AMI.

## 9. Estado operativo de la infraestructura

La arquitectura fue implementada y probada durante el desarrollo.

Se verificó exitosamente la construcción de una Golden AMI mediante GitHub Actions, incluyendo la instalación de Docker y AWS CLI v2.

Posteriormente, se eliminaron los recursos temporales de construcción: instancias EC2, AMI, snapshot y red dedicada de Packer.

El bucket S3 utilizado para el estado remoto y los roles IAM/OIDC se conservan para reutilizarlos en futuros proyectos.

Por lo tanto, la existencia de una configuración Terraform en el repositorio no implica que sus recursos estén actualmente desplegados en AWS.

## 10. Consideraciones y mejoras futuras

Las siguientes mejoras permitirían completar y ampliar la arquitectura:

- Automatizar la publicación de imágenes Docker en Amazon ECR.
- Completar y validar el despliegue end-to-end de la aplicación.
- Definir un mecanismo de acceso privado a la aplicación.
- Evaluar un Application Load Balancer si se requiere exposición controlada del servicio.
- Evaluar alta disponibilidad mediante múltiples Availability Zones.
- Revisar y endurecer las políticas IAM y las reglas de seguridad.

---

**Fin del documento de arquitectura.**