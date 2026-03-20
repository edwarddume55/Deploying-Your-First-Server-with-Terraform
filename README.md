This project demonstrates deploying a web server on AWS using Terraform. Infrastructure as Code (IaC) allows us to provision and manage infrastructure through code rather than manual processes.

## What I Built
- **EC2 Instance** (t3.micro) running Amazon Linux 2
- **Nginx Web Server** serving a custom HTML page
- **Security Group** allowing HTTP traffic on port 80
- **Automated Setup** via user data script

## Prerequisites
- [Terraform](https://developer.hashicorp.com/terraform/downloads) installed (v1.0+)
- [AWS CLI](https://aws.amazon.com/cli/) configured with credentials
- AWS account (Free Tier eligible)

