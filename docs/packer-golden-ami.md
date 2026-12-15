# Packer - Golden AMI

## 1. Objetivo

El objetivo de este módulo es construir una Golden AMI personalizada basada en Amazon Linux 2023, preparada para utilizarse en futuras instancias EC2 del proyecto.

La imagen incluye las herramientas necesarias para ejecutar aplicaciones contenerizadas y trabajar con servicios de AWS sin tener que instalar Docker y AWS CLI en cada instancia desde cero.

La construcción se realiza mediante Packer y se integra con GitHub Actions para automatizar el proceso.

## 2. Tecnologías utilizadas

- HashiCorp Packer 1.16.3.
- Amazon Linux 2023.
- AWS EC2.
- AWS EBS.
- Docker.
- AWS CLI v2.
- GitHub Actions.
- AWS IAM OIDC.
- Terraform para la infraestructura de red.

## 3. Configuración de Packer

El archivo principal es:

`packer/amazon-linux.pkr.hcl`

Se utiliza el plugin oficial de Amazon:

- Source: `github.com/hashicorp/amazon`
- Versión: `~> 1`

El builder utilizado es `amazon-ebs`, que permite lanzar una instancia EC2 temporal, provisionarla y generar una AMI a partir de ella.

### Configuración del builder

| Propiedad | Valor |
|---|---|
| Builder | `amazon-ebs` |
| Región | `us-east-1` |
| Instance Type | `t2.micro` |
| Sistema operativo base | Amazon Linux 2023 |
| Arquitectura | x86_64 |
| Usuario SSH | `ec2-user` |
| VPC | Variable `vpc_id` |
| Subnet | Variable `subnet_id` |
| Public IP | Habilitada |

La AMI de origen se selecciona mediante filtros para obtener la versión más reciente de Amazon Linux 2023 compatible con la arquitectura x86_64.

El propietario de la imagen base se restringe al identificador oficial de Amazon: `137112412989`.

### Nombre y etiquetas

Cada construcción genera un nombre único mediante una marca temporal:

`cicd-project-golden-ami-YYYYMMDD-hhmmss`

La AMI incorpora etiquetas para identificar el proyecto y su administración:

- `Name`: `cicd-project-golden-ami`
- `Project`: `CI-CD-Pipeline`
- `Environment`: `Dev`
- `ManagedBy`: `Packer`

Los snapshots también reciben etiquetas de identificación.

## 4. Infraestructura temporal

Packer utiliza la VPC y la subnet pública creadas por el módulo `terraform-packer-network`.

Los identificadores se obtienen del estado remoto de Terraform y se pasan al builder mediante las variables:

- `vpc_id`
- `subnet_id`
- `aws_region`

Durante la construcción, Packer crea los recursos temporales necesarios, incluyendo una instancia EC2 y un Security Group temporal.

La opción `temporary_security_group_source_public_ip = true` limita el acceso SSH temporal a la IP pública del runner que ejecuta el proceso.

Una vez finalizada la construcción, Packer limpia los recursos temporales que administra.

## 5. Provisionamiento de la Golden AMI

El script responsable de instalar las herramientas es:

`packer/scripts/install-tools.sh`

El script realiza las siguientes operaciones:

1. Actualiza los paquetes del sistema mediante `dnf update`.
2. Instala Docker y unzip.
3. Habilita el servicio Docker para que arranque automáticamente.
4. Descarga AWS CLI v2 desde el sitio oficial de AWS.
5. Descomprime e instala AWS CLI.
6. Elimina los archivos temporales de instalación.
7. Comprueba las versiones de Docker y AWS CLI.
8. Verifica que Docker esté habilitado.

**Importante:** no se instala `curl` mediante DNF porque Amazon Linux 2023 utiliza `curl-minimal`, lo que puede provocar conflictos de paquetes. Se utiliza el ejecutable ya disponible en la imagen base.

### Limpieza de la imagen

Después del provisionamiento, Packer ejecuta comandos adicionales para:

- Limpiar la caché de DNF.
- Eliminar `/var/cache/dnf`.
- Ejecutar `cloud-init clean --logs`.

Esto ayuda a reducir archivos temporales y evitar que información de inicialización de la instancia de construcción quede en la imagen final.

## 6. Integración con GitHub Actions

El workflow responsable es:

`.github/workflows/packer.yml`

Se ejecuta manualmente mediante `workflow_dispatch` y ofrece tres modos de ejecución.

### validate_only

Realiza validaciones de configuración sin acceder a AWS.

Incluye:

- Instalación y configuración de Packer.
- Inicialización de plugins.
- `packer fmt -check`.
- `packer validate` con valores de prueba para las variables de red.

Este modo permite comprobar la configuración antes de utilizar recursos reales.

### integration_check

Comprueba la integración entre Packer, Terraform y AWS.

Incluye:

- Autenticación en AWS mediante OIDC.
- Inicialización del backend remoto de Terraform.
- Consulta de los outputs de red.
- Validación de los identificadores de VPC y subnet.
- Validación de la configuración de Packer con los valores reales.
- Verificación de los roles IAM utilizados.

No realiza la construcción de la AMI.

### build

Ejecuta el proceso completo:

1. Valida la configuración de Packer.
2. Obtiene los outputs de Terraform.
3. Asume el rol IAM correspondiente mediante OIDC.
4. Construye la instancia temporal.
5. Instala y verifica las herramientas.
6. Genera la Golden AMI.
7. Genera el archivo `packer-manifest.json`.
8. Publica el manifiesto como artifact de GitHub Actions.

## 7. Autenticación y permisos

El workflow utiliza GitHub Actions OIDC para asumir el rol IAM `packer-ami`.

No se almacenan access keys ni secret keys permanentes de AWS en GitHub.

El workflow utiliza los permisos:

- `contents: read`
- `id-token: write`

La autenticación se realiza mediante `aws-actions/configure-aws-credentials@v4`.

El rol `terraform-packer-network` se utiliza para consultar la infraestructura y el estado remoto de Terraform; el rol `packer-ami` se utiliza para las operaciones de construcción de la imagen.

## 8. Resultado de la construcción

La construcción de la Golden AMI fue ejecutada exitosamente en AWS.

Durante la verificación se comprobó:

| Herramienta | Resultado |
|---|---|
| Docker | Instalación exitosa |
| AWS CLI | Instalación exitosa |
| Servicio Docker | Habilitado |
| Golden AMI | Generada exitosamente |
| Packer Manifest | Generado y publicado como artifact |

Versiones verificadas durante aquella construcción:

- Docker 25.0.14.
- AWS CLI 2.43.7.

El manifiesto permite consultar información de la imagen generada y los resultados del proceso.

## 9. Costos y limpieza

La construcción de una Golden AMI utiliza recursos de AWS que pueden generar costos, entre ellos:

- Instancia EC2 temporal.
- Volúmenes EBS.
- Snapshot de la imagen.
- AMI registrada.

Una vez que la imagen deja de ser necesaria, es importante eliminarla correctamente.

En este proyecto se realizó la limpieza posterior:

- Instancia EC2 temporal terminada.
- Golden AMI desregistrada.
- Snapshot asociado eliminado.
- VPC y recursos de red temporales destruidos.

El bucket S3 utilizado para el estado remoto de Terraform y los roles IAM/OIDC se conservaron para futuros usos.

## 10. Estado del módulo

- [x] Configuración de Packer implementada.
- [x] Plugin Amazon inicializado.
- [x] Amazon Linux 2023 seleccionado como imagen base.
- [x] Docker instalado y verificado.
- [x] AWS CLI v2 instalado y verificado.
- [x] Limpieza de archivos temporales.
- [x] Integración con Terraform.
- [x] Autenticación AWS mediante OIDC.
- [x] Modo `validate_only` implementado.
- [x] Modo `integration_check` implementado.
- [x] Modo `build` implementado.
- [x] Golden AMI construida exitosamente.
- [x] Manifiesto publicado como artifact.
- [x] Recursos temporales eliminados después de la construcción.

**Estado final:** la construcción de la Golden AMI fue probada exitosamente en una cuenta real de AWS. La imagen y los recursos temporales fueron eliminados posteriormente para evitar costos innecesarios. La configuración y el workflow permanecen en el repositorio para futuras ejecuciones.