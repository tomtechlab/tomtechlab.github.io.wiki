```terraform
terraform {
  required_version = "= 1.6.6"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "= 5.31.0"
    }
  }

  backend "local" {
    path = "mystate/terraform.tfstate"
  }
}

provider "aws" {
  region                   = var.aws_region
  shared_config_files      = [var.shared_config_files]
  shared_credentials_files = [var.shared_credentials_files]
  //profile                 = "default"
}
```