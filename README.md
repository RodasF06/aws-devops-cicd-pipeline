# Proyecto CI/CD en AWS: Infraestructura como CÃ³digo y Golden AMI

## DescripciÃ³n general

Este proyecto implementa una arquitectura de infraestructura y automatizaciÃ³n en AWS utilizando **Terraform, Packer, Docker y GitHub Actions**.

El objetivo es construir un entorno reproducible para desplegar una aplicaciÃ³n web contenerizada, incorporando prÃ¡cticas de Infrastructure as Code (IaC), integraciÃ³n continua, autenticaciÃ³n segura mediante OpenID Connect (OIDC) y creaciÃ³n de imÃ¡genes personalizadas de Amazon EC2.

La infraestructura se organiza en dos mÃ³dulos de Terraform independientes:

- `terraform-packer-network`: crea una red temporal dedicada a la construcciÃ³n de Golden AMI.
- `terraform-local`: define la infraestructura de ejecuciÃ³n de la aplicaciÃ³n, incluyendo VPC, subredes, endpoints privados, ECR, IAM y CloudWatch.

La construcciÃ³n de imÃ¡genes se realiza mediante Packer y los workflows de GitHub Actions permiten validar y ejecutar las distintas etapas del proyecto.

## Arquitectura

### Componentes principales

| TecnologÃ­a          | Responsabilidad                                        |
| ------------------- | ------------------------------------------------------ |
| AWS                 | Plataforma de infraestructura cloud.                   |
| Terraform           | Aprovisionamiento y administraciÃ³n de infraestructura. |
| Packer              | ConstrucciÃ³n de Golden AMI personalizadas.             |
| Amazon EC2          | Infraestructura de cÃ³mputo.                            |
| Amazon VPC          | Aislamiento y segmentaciÃ³n de red.                     |
| Amazon ECR          | Registro privado de imÃ¡genes Docker.                   |
| Docker              | ContenerizaciÃ³n de la aplicaciÃ³n.                      |
| Nginx               | Servidor web de la aplicaciÃ³n.                         |
| AWS IAM             | Roles y permisos para los servicios.                   |
| AWS Systems Manager | AdministraciÃ³n de instancias y parÃ¡metros.             |
| Amazon CloudWatch   | CentralizaciÃ³n de logs.                                |
| GitHub Actions      | AutomatizaciÃ³n de validaciones y procesos CI/CD.       |
| OpenID Connect      | AutenticaciÃ³n federada entre GitHub Actions y AWS.     |
| Amazon S3           | Almacenamiento del estado remoto de Terraform.         |

### MÃ³dulos de infraestructura

**1. Red para construcciÃ³n de Golden AMI**

El mÃ³dulo `terraform-packer-network` crea:

- VPC dedicada con CIDR `10.20.0.0/16`.
- Internet Gateway.
- Subred pÃºblica `10.20.1.0/24`.
- Tabla de rutas con salida a Internet.
- AsociaciÃ³n entre la subred y la tabla de rutas.

Esta infraestructura permite que Packer lance una instancia temporal para instalar y configurar las herramientas necesarias.

**2. Infraestructura de ejecuciÃ³n de la aplicaciÃ³n**

El mÃ³dulo `terraform-local` contempla:

- VPC con subred pÃºblica y privada.
- Internet Gateway y tablas de rutas.
- Endpoint Gateway para Amazon S3.
- Endpoints Interface para ECR, SSM, CloudWatch Logs y STS.
- Repositorio privado de Amazon ECR.
- Instancia EC2 opcional en la subred privada.
- IAM Instance Profile con permisos para ECR, SSM y CloudWatch.
- ParÃ¡metro de configuraciÃ³n en Systems Manager Parameter Store.
- Log Group de CloudWatch con retenciÃ³n de siete dÃ­as.

La instancia EC2 se encuentra deshabilitada por defecto mediante la variable `deploy_ec2`.

## Golden AMI con Packer

El proyecto utiliza Packer para construir una imagen personalizada basada en Amazon Linux 2023.

Durante el proceso se instalan y configuran:

- Docker.
- AWS CLI versiÃ³n 2.
- Dependencias necesarias para la instalaciÃ³n.

Docker queda habilitado para iniciarse automÃ¡ticamente cuando arranque una instancia basada en la imagen.

La construcciÃ³n genera:

- Una Amazon Machine Image (AMI).
- Un snapshot asociado.
- Un archivo `packer-manifest.json` con informaciÃ³n de la imagen generada.

La configuraciÃ³n utiliza una instancia temporal en la red creada por Terraform y elimina los archivos temporales de instalaciÃ³n antes de generar la imagen.

## AutomatizaciÃ³n con GitHub Actions

El repositorio contiene tres workflows principales.

### 1. Terraform CI

Archivo: `.github/workflows/terraform.yml`

Se ejecuta ante cambios en `main` y eventos de Pull Request.

Realiza:

- ValidaciÃ³n de formato de Terraform.
- InicializaciÃ³n de Terraform sin backend.
- ValidaciÃ³n de configuraciÃ³n.
- ConstrucciÃ³n de la imagen Docker para comprobar el Dockerfile y el contexto de la aplicaciÃ³n.

Este workflow no realiza `terraform apply`, no publica imÃ¡genes en ECR ni despliega infraestructura.

### 2. Terraform - Packer Network

Archivo: `.github/workflows/terraform-packer-network.yml`

Permite administrar manualmente la infraestructura temporal de construcciÃ³n.

Incluye:

- ValidaciÃ³n de las opciones de ejecuciÃ³n.
- GeneraciÃ³n y revisiÃ³n de planes de Terraform.
- AplicaciÃ³n controlada de infraestructura.
- DestrucciÃ³n controlada de infraestructura.
- Almacenamiento remoto del estado en Amazon S3.

La aplicaciÃ³n y destrucciÃ³n se ejecutan mediante opciones explÃ­citas del workflow.

### 3. Packer - Golden AMI

Archivo: `.github/workflows/packer.yml`

Ofrece tres modalidades de ejecuciÃ³n:

| Modalidad           | FunciÃ³n                                                                                         |
| ------------------- | ----------------------------------------------------------------------------------------------- |
| `validate_only`     | Inicializa, formatea y valida la configuraciÃ³n de Packer sin acceder a AWS.                     |
| `integration_check` | Comprueba la integraciÃ³n con Terraform, los outputs de red y la autenticaciÃ³n OIDC en AWS.      |
| `build`             | Ejecuta la construcciÃ³n de la Golden AMI y publica el manifest como artifact de GitHub Actions. |

## AutenticaciÃ³n y seguridad

La autenticaciÃ³n de GitHub Actions con AWS utiliza **OpenID Connect (OIDC)**.

Este mecanismo permite asumir roles IAM mediante credenciales temporales, evitando almacenar claves de acceso permanentes de AWS en el repositorio.

Se utilizan roles diferenciados para:

- AdministraciÃ³n de la infraestructura de red de Packer.
- ConstrucciÃ³n de Golden AMI.

El acceso federado estÃ¡ restringido al repositorio y a la rama configurados en la polÃ­tica de confianza de IAM.

AdemÃ¡s, la instancia EC2 utiliza un IAM Instance Profile para acceder a los servicios AWS necesarios, sin incorporar credenciales directamente en el cÃ³digo.

## AplicaciÃ³n web

La aplicaciÃ³n consiste en una pÃ¡gina HTML estÃ¡tica servida mediante Nginx dentro de un contenedor Docker.

Su imagen se construye a partir de:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

El contenedor utiliza el puerto 80 para servir el contenido web.

La configuraciÃ³n de Terraform contempla que EC2 obtenga la imagen `latest` desde Amazon ECR y ejecute el contenedor mediante User Data.

**Estado de integraciÃ³n:** el workflow CI construye la imagen localmente, pero todavÃ­a no automatiza su publicaciÃ³n en ECR. Por lo tanto, la imagen debe estar disponible previamente en el repositorio para que el proceso de inicializaciÃ³n de EC2 pueda descargarla.

La instancia tambiÃ©n tiene un Security Group sin reglas de ingreso configuradas. El servicio web no estÃ¡ expuesto pÃºblicamente en la configuraciÃ³n actual.

## Estado de implementaciÃ³n

Las siguientes funcionalidades fueron implementadas y verificadas durante el desarrollo:

- [x] Infraestructura de red para construcciÃ³n de Golden AMI mediante Terraform.
- [x] Backend remoto de Terraform en Amazon S3.
- [x] AutenticaciÃ³n GitHub Actions - AWS mediante OIDC.
- [x] ValidaciÃ³n de configuraciÃ³n de Terraform y Packer.
- [x] ConstrucciÃ³n de Golden AMI con Amazon Linux 2023.
- [x] InstalaciÃ³n y verificaciÃ³n de Docker y AWS CLI v2.
- [x] GeneraciÃ³n y publicaciÃ³n del manifest de Packer como artifact.
- [x] ConfiguraciÃ³n de infraestructura de ejecuciÃ³n con subredes privadas y endpoints VPC.
- [x] ConfiguraciÃ³n de ECR, IAM, SSM y CloudWatch en Terraform.

### Integraciones pendientes

- [ ] Automatizar la publicaciÃ³n de imÃ¡genes Docker en Amazon ECR.
- [ ] Completar y validar el despliegue end-to-end de la aplicaciÃ³n.
- [ ] Definir el mecanismo de acceso a la aplicaciÃ³n privada.
- [ ] Evaluar mejoras de disponibilidad y escalabilidad, como un Application Load Balancer.

## Estructura del repositorio

```text
aws-devops-cicd-pipeline/
â”‚
â”œâ”€â”€ .github/
â”‚   â””â”€â”€ workflows/
â”‚       â”œâ”€â”€ packer.yml
â”‚       â”œâ”€â”€ terraform-packer-network.yml
â”‚       â””â”€â”€ terraform.yml
â”‚
â”œâ”€â”€ app/
â”‚   â”œâ”€â”€ Dockerfile
â”‚   â””â”€â”€ index.html
â”‚
â”œâ”€â”€ packer/
â”‚   â”œâ”€â”€ amazon-linux.pkr.hcl
â”‚   â””â”€â”€ scripts/
â”‚       â””â”€â”€ install-tools.sh
â”‚
â”œâ”€â”€ terraform-local/
â”‚   â”œâ”€â”€ cloudwatch.tf
â”‚   â”œâ”€â”€ compute.tf
â”‚   â”œâ”€â”€ main.tf
â”‚   â”œâ”€â”€ outputs.tf
â”‚   â”œâ”€â”€ security.tf
â”‚   â”œâ”€â”€ ssm.tf
â”‚   â”œâ”€â”€ variables.tf
â”‚   â””â”€â”€ vpc.tf
â”‚
â”œâ”€â”€ terraform-packer-network/
â”‚   â”œâ”€â”€ main.tf
â”‚   â”œâ”€â”€ outputs.tf
â”‚   â”œâ”€â”€ security.tf
â”‚   â”œâ”€â”€ variables.tf
â”‚   â””â”€â”€ vpc.tf
â”‚
â”œâ”€â”€ docs/
â”‚   â”œâ”€â”€ architecture.md
â”‚   â”œâ”€â”€ github-actions-oidc.md
â”‚   â”œâ”€â”€ terraform-local.md
â”‚   â”œâ”€â”€ terraform-packer-network.md
â”‚   â”œâ”€â”€ packer-golden-ami.md
â”‚   â””â”€â”€ deployment-and-cleanup.md
â”‚
â””â”€â”€ README.md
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

Las versiones y configuraciones especÃ­ficas se detallan en los mÃ³dulos y workflows.

## DocumentaciÃ³n tÃ©cnica

La documentaciÃ³n complementaria se encuentra en `docs/`:

- [Arquitectura del proyecto](docs/architecture.md)
- [AutenticaciÃ³n OIDC con GitHub Actions](docs/github-actions-oidc.md)
- [Infraestructura de ejecuciÃ³n con Terraform](docs/terraform-local.md)
- [Red para Packer con Terraform](docs/terraform-packer-network.md)
- [ConstrucciÃ³n de Golden AMI](docs/packer-golden-ami.md)
- [Despliegue y limpieza de recursos](docs/deployment-and-cleanup.md)

## Consideraciones de costos

Los recursos de AWS pueden generar cargos mientras permanecen activos.

La infraestructura temporal de Packer incluye instancias EC2, almacenamiento EBS, snapshots y recursos de red. Se recomienda destruir los recursos temporales y eliminar las AMI y snapshots cuando ya no sean necesarios.

El bucket S3 utilizado para el estado remoto y los roles IAM/OIDC se conservan para reutilizarlos en futuros proyectos.

Antes de ejecutar operaciones de aplicaciÃ³n o destrucciÃ³n, revisar siempre los planes de Terraform y los recursos afectados.

---

**Proyecto personal de aprendizaje y portfolio orientado a Cloud Engineering, DevOps, AWS e Infrastructure as Code.**
