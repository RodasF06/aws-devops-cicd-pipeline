# Proyecto CI/CD en AWS: Infraestructura como Código y Golden AMI

## Descripción general

Este proyecto implementa una arquitectura de infraestructura y automatización en AWS utilizando **Terraform, Packer, Docker y GitHub Actions**.

El objetivo es construir un entorno reproducible para desplegar una aplicación web contenerizada, incorporando prácticas de Infrastructure as Code (IaC), integración continua, autenticación segura mediante OpenID Connect (OIDC) y creación de imágenes personalizadas de Amazon EC2.

La infraestructura se organiza en dos módulos de Terraform independientes:

- `terraform-packer-network`: crea una red temporal dedicada a la construcción de Golden AMI.
- `terraform-local`: define la infraestructura de ejecución de la aplicación, incluyendo VPC, subredes, endpoints privados, ECR, IAM y CloudWatch.

La construcción de imágenes se realiza mediante Packer y los workflows de GitHub Actions permiten validar y ejecutar las distintas etapas del proyecto.

## Arquitectura

### Componentes principales

| Tecnología          | Responsabilidad                                        |
| ------------------- | ------------------------------------------------------ |
| AWS                 | Plataforma de infraestructura cloud.                   |
| Terraform           | Aprovisionamiento y administración de infraestructura. |
| Packer              | Construcción de Golden AMI personalizadas.             |
| Amazon EC2          | Infraestructura de cómputo.                            |
| Amazon VPC          | Aislamiento y segmentación de red.                     |
| Amazon ECR          | Registro privado de imágenes Docker.                   |
| Docker              | Contenerización de la aplicación.                      |
| Nginx               | Servidor web de la aplicación.                         |
| AWS IAM             | Roles y permisos para los servicios.                   |
| AWS Systems Manager | Administración de instancias y parámetros.             |
| Amazon CloudWatch   | Centralización de logs.                                |
| GitHub Actions      | Automatización de validaciones y procesos CI/CD.       |
| OpenID Connect      | Autenticación federada entre GitHub Actions y AWS.     |
| Amazon S3           | Almacenamiento del estado remoto de Terraform.         |

### Módulos de infraestructura

**1. Red para construcción de Golden AMI**

El módulo `terraform-packer-network` crea:

- VPC dedicada con CIDR `10.20.0.0/16`.
- Internet Gateway.
- Subred pública `10.20.1.0/24`.
- Tabla de rutas con salida a Internet.
- Asociación entre la subred y la tabla de rutas.

Esta infraestructura permite que Packer lance una instancia temporal para instalar y configurar las herramientas necesarias.

**2. Infraestructura de ejecución de la aplicación**

El módulo `terraform-local` contempla:

- VPC con subred pública y privada.
- Internet Gateway y tablas de rutas.
- Endpoint Gateway para Amazon S3.
- Endpoints Interface para ECR, SSM, CloudWatch Logs y STS.
- Repositorio privado de Amazon ECR.
- Instancia EC2 opcional en la subred privada.
- IAM Instance Profile con permisos para ECR, SSM y CloudWatch.
- Parámetro de configuración en Systems Manager Parameter Store.
- Log Group de CloudWatch con retención de siete días.

La instancia EC2 se encuentra deshabilitada por defecto mediante la variable `deploy_ec2`.

## Golden AMI con Packer

El proyecto utiliza Packer para construir una imagen personalizada basada en Amazon Linux 2023.

Durante el proceso se instalan y configuran:

- Docker.
- AWS CLI versión 2.
- Dependencias necesarias para la instalación.

Docker queda habilitado para iniciarse automáticamente cuando arranque una instancia basada en la imagen.

La construcción genera:

- Una Amazon Machine Image (AMI).
- Un snapshot asociado.
- Un archivo `packer-manifest.json` con información de la imagen generada.

La configuración utiliza una instancia temporal en la red creada por Terraform y elimina los archivos temporales de instalación antes de generar la imagen.

## Automatización con GitHub Actions

El repositorio contiene tres workflows principales.

### 1. Terraform CI

Archivo: `.github/workflows/terraform.yml`

Se ejecuta ante cambios en `main` y eventos de Pull Request.

Realiza:

- Validación de formato de Terraform.
- Inicialización de Terraform sin backend.
- Validación de configuración.
- Construcción de la imagen Docker para comprobar el Dockerfile y el contexto de la aplicación.

Este workflow no realiza `terraform apply`, no publica imágenes en ECR ni despliega infraestructura.

### 2. Terraform - Packer Network

Archivo: `.github/workflows/terraform-packer-network.yml`

Permite administrar manualmente la infraestructura temporal de construcción.

Incluye:

- Validación de las opciones de ejecución.
- Generación y revisión de planes de Terraform.
- Aplicación controlada de infraestructura.
- Destrucción controlada de infraestructura.
- Almacenamiento remoto del estado en Amazon S3.

La aplicación y destrucción se ejecutan mediante opciones explícitas del workflow.

### 3. Packer - Golden AMI

Archivo: `.github/workflows/packer.yml`

Ofrece tres modalidades de ejecución:

| Modalidad           | Función                                                                                         |
| ------------------- | ----------------------------------------------------------------------------------------------- |
| `validate_only`     | Inicializa, formatea y valida la configuración de Packer sin acceder a AWS.                     |
| `integration_check` | Comprueba la integración con Terraform, los outputs de red y la autenticación OIDC en AWS.      |
| `build`             | Ejecuta la construcción de la Golden AMI y publica el manifest como artifact de GitHub Actions. |

## Autenticación y seguridad

La autenticación de GitHub Actions con AWS utiliza **OpenID Connect (OIDC)**.

Este mecanismo permite asumir roles IAM mediante credenciales temporales, evitando almacenar claves de acceso permanentes de AWS en el repositorio.

Se utilizan roles diferenciados para:

- Administración de la infraestructura de red de Packer.
- Construcción de Golden AMI.

El acceso federado está restringido al repositorio y a la rama configurados en la política de confianza de IAM.

Además, la instancia EC2 utiliza un IAM Instance Profile para acceder a los servicios AWS necesarios, sin incorporar credenciales directamente en el código.

## Aplicación web

La aplicación consiste en una página HTML estática servida mediante Nginx dentro de un contenedor Docker.

Su imagen se construye a partir de:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

El contenedor utiliza el puerto 80 para servir el contenido web.

La configuración de Terraform contempla que EC2 obtenga la imagen `latest` desde Amazon ECR y ejecute el contenedor mediante User Data.

**Estado de integración:** el workflow CI construye la imagen localmente, pero todavía no automatiza su publicación en ECR. Por lo tanto, la imagen debe estar disponible previamente en el repositorio para que el proceso de inicialización de EC2 pueda descargarla.

La instancia también tiene un Security Group sin reglas de ingreso configuradas. El servicio web no está expuesto públicamente en la configuración actual.

## Estado de implementación

Las siguientes funcionalidades fueron implementadas y verificadas durante el desarrollo:

- [x] Infraestructura de red para construcción de Golden AMI mediante Terraform.
- [x] Backend remoto de Terraform en Amazon S3.
- [x] Autenticación GitHub Actions - AWS mediante OIDC.
- [x] Validación de configuración de Terraform y Packer.
- [x] Construcción de Golden AMI con Amazon Linux 2023.
- [x] Instalación y verificación de Docker y AWS CLI v2.
- [x] Generación y publicación del manifest de Packer como artifact.
- [x] Configuración de infraestructura de ejecución con subredes privadas y endpoints VPC.
- [x] Configuración de ECR, IAM, SSM y CloudWatch en Terraform.

### Integraciones pendientes

- [ ] Automatizar la publicación de imágenes Docker en Amazon ECR.
- [ ] Completar y validar el despliegue end-to-end de la aplicación.
- [ ] Definir el mecanismo de acceso a la aplicación privada.
- [ ] Evaluar mejoras de disponibilidad y escalabilidad, como un Application Load Balancer.

## Estructura del repositorio

```text
aws-devops-cicd-pipeline/
│
├── .github/
│   └── workflows/
│       ├── packer.yml
│       ├── terraform-packer-network.yml
│       └── terraform.yml
│
├── app/
│   ├── Dockerfile
│   └── index.html
│
├── packer/
│   ├── amazon-linux.pkr.hcl
│   └── scripts/
│       └── install-tools.sh
│
├── terraform-local/
│   ├── cloudwatch.tf
│   ├── compute.tf
│   ├── main.tf
│   ├── outputs.tf
│   ├── security.tf
│   ├── ssm.tf
│   ├── variables.tf
│   └── vpc.tf
│
├── terraform-packer-network/
│   ├── main.tf
│   ├── outputs.tf
│   ├── variables.tf
│   └── vpc.tf
│
├── docs/
│   ├── architecture.md
│   ├── github-actions-oidc.md
│   ├── terraform-local.md
│   ├── terraform-packer-network.md
│   ├── packer-golden-ami.md
│   └── deployment-and-cleanup.md
│
└── README.md
```

## Requisitos

Para trabajar con el proyecto se necesitan:

- Cuenta de AWS.
- Repositorio de GitHub.
- Terraform.
- Packer.
- Docker.
- Git.
- Roles IAM y proveedor OIDC configurados en AWS.
- Variables de repositorio de GitHub con los ARN de los roles correspondientes.

Las versiones y configuraciones específicas se detallan en los módulos y workflows.

## Documentación técnica

La documentación complementaria se encuentra en `docs/`:

- [Arquitectura del proyecto](docs/architecture.md)
- [Autenticación OIDC con GitHub Actions](docs/github-actions-oidc.md)
- [Infraestructura de ejecución con Terraform](docs/terraform-local.md)
- [Red para Packer con Terraform](docs/terraform-packer-network.md)
- [Construcción de Golden AMI](docs/packer-golden-ami.md)
- [Despliegue y limpieza de recursos](docs/deployment-and-cleanup.md)

## Consideraciones de costos

Los recursos de AWS pueden generar cargos mientras permanecen activos.

La infraestructura temporal de Packer incluye instancias EC2, almacenamiento EBS, snapshots y recursos de red. Se recomienda destruir los recursos temporales y eliminar las AMI y snapshots cuando ya no sean necesarios.

El bucket S3 utilizado para el estado remoto y los roles IAM/OIDC se conservan para reutilizarlos en futuros proyectos.

Antes de ejecutar operaciones de aplicación o destrucción, revisar siempre los planes de Terraform y los recursos afectados.

---

**Proyecto personal de aprendizaje y portfolio orientado a Cloud Engineering, DevOps, AWS e Infrastructure as Code.**
