### Prepare Files and Credentials

1. On the workstation that you have terraform installed, open VS Code and create two terraform files:
* main.tf
* variables.tf
2. In the variables.tf file, write the following code:
`variable "aws_region" {
  type = string
  default = "use-east-2"
}
variable "vpc_name" {
type = string
default = "demo_vpc"
}
variable "vpc_cidr" {
type = string
default = "10.0.0.0/16"
}
variable "private_subnets" {
default = {
"private_subnet_1" = 1
"private_subnet_2" = 2
"private_subnet_3" = 3
}
}
variable "public_subnets" {
default = {
"public_subnet_1" = 1
"public_subnet_2" = 2
"public_subnet_3" = 3
}
}
`
### Set Credentials for Terraform Deployment

1. In PowerShell, run the following cmdlets to set AWs credentials:
* PS C:\> $Env:AWS_ACCESS_KEY_ID="<YOUR ACCESS KEY>"
* PS C:\> $Env:AWS_SECRET_ACCESS_KEY="<YOUR SECRET KEY>"
2. In Bash (windows), set the following environment variables:
* export AWS_ACCESS_KEY_ID="<YOUR ACCESS KEY>"
* export AWS_SECRET_ACCESS_KEY="<YOUR SECRET KEY>"