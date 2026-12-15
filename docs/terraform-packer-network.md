# Terraform - Packer Network

## 1. Objetivo

El módulo `terraform-packer-network` crea la infraestructura de red temporal necesaria para que Packer pueda construir una Golden AMI en AWS.

Esta infraestructura proporciona conectividad a una instancia EC2 temporal durante el proceso de construcción de la imagen.

El módulo está separado de `terraform-local` para mantener aislada la infraestructura utilizada por Packer.

## 2. Tecnologías utilizadas

- Terraform 1.17.2.
- AWS Provider `~> 6.42`.
- Amazon VPC.
- Internet Gateway.
- Public Subnet.
- Route Table.
- Amazon S3 para el estado remoto.
- GitHub Actions con autenticación OIDC.

## 3. Backend remoto

El módulo utiliza un backend S3 para almacenar el estado de Terraform.

Configuración:

| Parámetro | Valor |
|---|---|
| Bucket | `tfstate-cicd-pipeline-proyecto-01` |
| Key | `terraform-packer-network/terraform.tfstate` |
| Región | `us-east-1` |
| Cifrado | Habilitado |
| State locking | `use_lockfile = true` |

El backend permite conservar el estado remoto entre ejecuciones de GitHub Actions y evitar depender del almacenamiento local del runner.

El bucket se conserva para reutilizarlo en otros proyectos.

## 4. Infraestructura de red

### VPC

Se crea una VPC dedicada para la construcción de la Golden AMI.

| Propiedad | Valor |
|---|---|
| Recurso Terraform | `aws_vpc.packer_vpc` |
| Name | `vpc-packer-network` |
| CIDR | `10.20.0.0/16` |
| DNS Support | Habilitado |
| DNS Hostnames | Habilitado |

### Internet Gateway

Se crea un Internet Gateway asociado a la VPC.

| Propiedad | Valor |
|---|---|
| Recurso Terraform | `aws_internet_gateway.packer_igw` |
| Name | `igw-packer-network` |

Permite que la subnet pública tenga conectividad hacia Internet mediante una ruta predeterminada.

### Public Subnet

La subnet pública se utiliza para alojar la instancia EC2 temporal creada por Packer.

| Propiedad | Valor |
|---|---|
| Recurso Terraform | `aws_subnet.packer_public_subnet` |
| Name | `subnet-packer-public` |
| CIDR | `10.20.1.0/24` |
| Availability Zone | `us-east-1a` |
| Public IP on Launch | Habilitado |

### Route Table

Se crea una tabla de rutas pública asociada a la subnet.

| Propiedad | Valor |
|---|---|
| Recurso Terraform | `aws_route_table.packer_public_rt` |
| Name | `rt-packer-public` |
| Ruta predeterminada | `0.0.0.0/0` |
| Target | Internet Gateway |

La asociación entre la tabla de rutas y la subnet permite la conectividad hacia Internet.

## 5. Security Group temporal de Packer

El archivo `security.tf` del módulo está vacío.

El Security Group utilizado durante la construcción de la AMI es administrado por Packer, mediante su configuración de `amazon-ebs`.

Se utiliza:

- `temporary_security_group_source_public_ip = true`
- Acceso SSH temporal desde la IP pública del runner de GitHub Actions.

Esto permite que Packer se conecte a la instancia EC2 temporal para ejecutar los provisioners.

El Security Group temporal no forma parte de los recursos administrados directamente por este módulo de Terraform.

## 6. Variables

El módulo define las siguientes variables:

| Variable | Valor predeterminado | Descripción |
|---|---|---|
| `region` | `us-east-1` | Región de AWS |
| `vpc_cidr_block` | `10.20.0.0/16` | CIDR de la VPC |
| `public_subnet_cidr_block` | `10.20.1.0/24` | CIDR de la subnet pública |
| `availability_zone` | `us-east-1a` | Zona de disponibilidad |
| `project_name` | `CI-CD-Pipeline` | Nombre del proyecto |
| `environment` | `Dev` | Entorno |

Las variables permiten modificar la configuración sin alterar directamente los recursos.

## 7. Outputs

El módulo expone tres outputs:

| Output | Descripción |
|---|---|
| `packer_vpc_id` | ID de la VPC |
| `packer_public_subnet_id` | ID de la subnet pública |
| `packer_public_subnet_cidr` | Bloque CIDR de la subnet |

Los outputs `packer_vpc_id` y `packer_public_subnet_id` son consumidos por el workflow de Packer para configurar la construcción de la AMI.

## 8. Integración con GitHub Actions

El workflow `.github/workflows/terraform-packer-network.yml` permite administrar el ciclo de vida de esta infraestructura.

Se ejecuta manualmente mediante `workflow_dispatch`.

Incluye tres operaciones principales:

1. **Plan:** inicializa Terraform, valida la configuración y genera un plan.
2. **Apply:** aplica el plan previamente generado cuando se autoriza la operación.
3. **Destroy:** genera y ejecuta un plan de destrucción cuando se autoriza expresamente.

El workflow utiliza GitHub Actions OIDC para asumir el rol IAM `terraform-packer-network`, sin almacenar credenciales permanentes de AWS.

También utiliza el Environment `aws-network-apply` para las operaciones de aplicación y destrucción.

## 9. Relación con Packer

El workflow `.github/workflows/packer.yml` consulta los outputs del estado remoto de Terraform para obtener:

- VPC ID.
- Public Subnet ID.

Estos valores se pasan a Packer mediante variables para configurar el builder `amazon-ebs`.

De esta manera, Packer utiliza la infraestructura de red creada por Terraform sin tener que definir nuevamente los recursos.

## 10. Costos y ciclo de vida

La infraestructura de red se diseñó para existir únicamente durante la construcción de la Golden AMI.

Una vez finalizado el proceso, puede destruirse mediante el workflow de Terraform.

Esto evita mantener recursos de red innecesarios y reduce los costos operativos.

El bucket S3 del backend y los roles IAM/OIDC se conservan para reutilizarlos en futuros proyectos.

**Importante:** la VPC, la subnet, el Internet Gateway y los recursos temporales de Packer fueron destruidos después de una construcción exitosa de la Golden AMI. Por lo tanto, este módulo describe la infraestructura implementada y probada, pero no implica que esos recursos continúen activos en AWS.

## 11. Estado del módulo

- [x] Backend remoto S3 configurado.
- [x] VPC dedicada creada mediante Terraform.
- [x] Internet Gateway configurado.
- [x] Subnet pública creada.
- [x] Tabla de rutas pública configurada.
- [x] Outputs consumidos por GitHub Actions.
- [x] Autenticación AWS mediante OIDC.
- [x] Apply ejecutado exitosamente.
- [x] Integración con Packer probada.
- [x] Infraestructura temporal destruida después de la construcción.

