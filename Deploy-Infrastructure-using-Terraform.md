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

3. You can also write your access credentials in the provider block of your configuration file
* `provider "aws" {
    region = "us-east-1"
    access_key = " ACCESS KEY HERE"
    secret_key = " SECRET KEY HERE
}`

**Note:** It is NOT recommended to hard code credentials into you configuration file.

### Deploy the AWS Infrastructure using Terraform
1. You can run the `terraform fmt` to format your code according to the styling
2. Run `terraform init` [initialize the working directory)
3. Run `terraform plan` [creates a plan for execution and allows you to preview the AWS environment]
4. Run `terraform apply` [this command applies the configuration]
* you can also run `terraform apply -auto-approve` to skip the confirmation value

### Note:

* Make sure you are in the correct region in the AWS console. If you have a different region set, you will not see the resources you provisioned in another region.

### Show Current State
To view the applied configuration utilize the terraform show command to view the resources created and find the IP address for
your instance.
* `terraform show`

### Adding or updating the configuration file

1. If you are wanting to add resources to your current configuration file, create the additional data and resource blocks and save the configuration.
2. Run `terraform plan` to review the proposed changes.
3. Run `terraform apply` to apply the changes and create the additional resource.

**Note:** You can run a `terraform fmt`to format the lines of code according to the style for better visualization