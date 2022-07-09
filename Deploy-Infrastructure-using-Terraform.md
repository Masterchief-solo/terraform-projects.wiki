### Prepare Files and Credentials

1. On the workstation that you have terraform installed, open VS Code and create two terraform files:
* main.tf
* variables.tf
### Set Credentials for Terraform Deployment

1. In PowerShell, run the following cmdlets to set AWs credentials:
* PS C:\> $Env:AWS_ACCESS_KEY_ID="<YOUR ACCESS KEY>"
* PS C:\> $Env:AWS_SECRET_ACCESS_KEY="<YOUR SECRET KEY>"
2. In Bash (windows), set the following environment variables:
* export AWS_ACCESS_KEY_ID="<YOUR ACCESS KEY>"
* export AWS_SECRET_ACCESS_KEY="<YOUR SECRET KEY>"