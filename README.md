EKS Project: Deploy a Node.js App on AWS EKS using Terraform and GitHub Actions

This project demonstrates how to deploy a containerized Node.js application on Amazon EKS using Docker, Terraform, and GitHub Actions for CI/CD automation.

Tools and Technologies Used:

- AWS Services:
  - Amazon EKS (Elastic Kubernetes Service)
  - Amazon EC2
  - Amazon ECR (Elastic Container Registry)
  - AWS IAM (Identity and Access Management)
- Docker for containerizing the Node.js application
- Terraform for provisioning AWS infrastructure
- GitHub Actions for CI/CD automation

Workflow Overview:

1. Provision EKS Cluster using Terraform
2. Push Code to GitHub to trigger GitHub Actions CI/CD
3. Build Docker Image and push it to Amazon ECR
4. Deploy the App to the EKS cluster automatically

GitHub Repository Secrets:

- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- (Optional) AWS_REGION
- (Optional) ECR_REPOSITORY

How to Deploy:

1. Open terminal and navigate to the terraform/ directory:
   cd terraform
   terraform init
   terraform apply

2. Push your code to GitHub:
   This will automatically trigger the GitHub Actions workflow.
   The pipeline builds the Docker image and deploys the application to the EKS cluster.

Project Structure:

eks-project/
  app/
    index.js
    package.json
    Dockerfile
  terraform/
    main.tf
    variables.tf
    outputs.tf
  .github/
    workflows/
      ci-cd.yml
  README.md

Notes:

- Ensure your IAM user has permissions to manage EKS, EC2, ECR, and IAM.
- Terraform creates the VPC, subnets, EKS cluster, and node groups automatically.
- You can manage your Kubernetes cluster using kubectl after configuration.

Author:

Pammi Ramireddy
