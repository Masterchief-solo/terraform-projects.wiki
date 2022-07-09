### Open the AWS Management Console
1. Select Services > VPC > VPC Dashboard
2. In the VPC console, select Create VPC

![vpc1](https://user-images.githubusercontent.com/90234449/178108435-d0633f5a-892e-460e-a27b-326cc266e4f5.png)

3. Give your VPC a name [eg. terra-vpc]
4. Set the IPv4 CIDR block to your preferred range [eg. 10.0.0.0/16

![vpc2](https://user-images.githubusercontent.com/90234449/178108565-81cd15c5-f550-4acb-b6c9-b2172128c5b7.png)

5. Click create VPC

### Create Public and Private subnets
1. In the VPC console, select Subnets from the navigation panel. Select Create Subnet.

![subnet1](https://user-images.githubusercontent.com/90234449/178108843-7d9699fe-029f-467c-aaea-1cf18f20d7c8.png)

2. Choose your recently created VPC from the dropdown menu.
3. Give your subnet a name [eg. private-subnet]
4. Select your Availability zone [eg. us-east-2]
5. Add your IPv4 CIDR block range
6. Select **_Create subnet_**

![subnet2](https://user-images.githubusercontent.com/90234449/178109194-156919bc-6860-4378-919d-8e3c8d762cd5.png)

