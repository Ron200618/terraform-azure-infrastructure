# Terraform Azure Infrastructure

This Terraform configuration creates an Azure resource group. Its name and
region are supplied as input variables.

## Prerequisites

- Terraform 1.3 or later
- An Azure subscription and permission to create resource groups
- Azure authentication configured for the AzureRM provider (for example, run
  `az login` with the Azure CLI and set `ARM_SUBSCRIPTION_ID`)

## Usage

Copy the example variables file and adjust the values for your deployment:

```sh
cp terraform.tfvars.example terraform.tfvars
```

Initialize Terraform, review the proposed changes, and apply them:

```sh
terraform init
terraform plan
terraform apply
```

Terraform prints the resource group ID, name, and location as outputs. To
remove the resource group created by this configuration, run
`terraform destroy`.

Terraform state and local variable files are excluded from version control.
