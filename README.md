# Terraform Docker Container Task

## Objective
Provision a Docker container using Terraform.

## Tools
- Terraform
- Docker

## Instructions

1. Initialize Terraform:
   ```
   terraform init
   ```

2. View the execution plan:
   ```
   terraform plan
   ```

3. Apply the configuration:
   ```
   terraform apply
   ```

4. View current state:
   ```
   terraform state list
   ```

5. To destroy:
   ```
   terraform destroy
   ```

## Output

This configuration pulls the `nginx:latest` Docker image and runs a container named `nginx_container` on port 8080.