### Prepare Files and Credentials

1. On the workstation that you have terraform installed, open VS Code and create two terraform files:
* main.tf
* variables.tf
2. In the variables.tf file, write the following code:
`variable "aws_region" {
  type = string
  default = "use-east-2"
}`