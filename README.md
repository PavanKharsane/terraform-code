# VPC Creation Using Terraform

This repository contains Terraform configuration to create a complete AWS VPC setup with public and private subnets.

## Infrastructure Components

- **VPC** with configurable CIDR block
- **Internet Gateway** for public subnet internet access
- **Public Subnet** with auto-assigned public IPs
- **Private Subnet** for internal resources
- **Route Tables** for both public and private subnets
- **Availability Zone** support (dynamic lookup)

## Prerequisites

- Terraform >= 1.0
- AWS Account with appropriate credentials configured
- AWS CLI configured with valid credentials

## Usage

### Initialize Terraform

```bash
terraform init
```

### Plan the Infrastructure

```bash
terraform plan
```

### Apply the Configuration

```bash
terraform apply
```

### Destroy the Infrastructure

```bash
terraform destroy
```

## Variables

- `vpc_cidr`: CIDR block for VPC (default: `10.0.0.0/16`)
- `public_subnet_cidr`: CIDR block for public subnet (default: `10.0.1.0/24`)
- `private_subnet_cidr`: CIDR block for private subnet (default: `10.0.2.0/24`)

## Outputs

- `vpc_id`: ID of the created VPC
- `public_subnet_id`: ID of the public subnet
- `private_subnet_id`: ID of the private subnet

## Files

- `main.tf`: Main Terraform configuration with VPC and network resources
- `provider.tf`: AWS provider configuration
- `variables.tf`: Variable definitions
- `outputs.tf`: Output definitions

## License

MIT
