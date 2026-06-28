# AWS EC2 Docker Deployment with Terraform

This project provisions an Amazon EC2 instance using Terraform, installs Docker on it, and runs an Nginx container on port 80.

## Overview

The infrastructure includes:
- An AWS security group allowing SSH and HTTP traffic
- An EC2 instance in the `ap-south-1` region
- Docker installation through user data
- A running Nginx container exposed on port 80

## Files Included

- `ec2.tf` – Defines the security group and EC2 instance
- `providers.tf` – Configures the AWS provider
- `screenshots/` – Visual evidence of the deployment process

## Prerequisites

Before running this project, make sure you have:
- Terraform installed
- An AWS account
- AWS CLI configured with valid credentials
- An existing EC2 key pair named `my-key-pair`

## Deployment Steps

1. Initialize Terraform:
   ```bash
   terraform init
   ```

2. Preview the infrastructure changes:
   ```bash
   terraform plan
   ```

3. Apply the configuration:
   ```bash
   terraform apply
   ```

4. Confirm the instance and Docker container are running.

## Verification Screenshots

Below are screenshots from the deployment workflow:

![EC2 Instance Running](screenshots/ec2-running.png)

![Docker Status Running on EC2](screenshots/docker-status-running-ec2.png)

![Docker Port Mapping](screenshots/docker-port.png)

![Terraform Resource Creation Success](screenshots/terraform-resource-creation-success.png)

## Notes

- Update the AWS region and key pair name if needed.
- Ensure your security group rules match your intended access policy.
- The current configuration exposes port 80 publicly for the Nginx container.

## Cleanup

To destroy the created infrastructure:

```bash
terraform destroy
```
