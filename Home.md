**Wiki: EC2 Provisioning with GitHub Actions and Terraform**
Overview
This guide explains how to provision and destroy EC2 instances using GitHub Actions and Terraform. The workflows automate the process of deploying and managing infrastructure on AWS.

**Prerequisites**
**AWS Account:** Ensure you have an AWS account with sufficient permissions to create and destroy EC2 instances.
GitHub Secrets: Add your AWS credentials as GitHub Secrets:
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
Terraform Configuration: Ensure your repository contains a valid Terraform configuration file for provisioning EC2 instances.
Provisioning EC2 Instances
The provisioning workflow is triggered automatically when changes are pushed to the main branch.
The workflow performs the following steps:
Checks out the repository.
Sets up Terraform.
Initializes Terraform.
Plans and applies the Terraform configuration to provision EC2 instances.
Once the workflow completes, log in to the AWS Management Console to verify that the EC2 instance has been created.
Destroying EC2 Instances
The destroy workflow is triggered manually from the GitHub Actions interface.

**The workflow performs the following steps:**
Checks out the repository.
Downloads the Terraform state file (if applicable).
Sets up Terraform.
Initializes Terraform.
Destroys the EC2 instances created by the provisioning workflow.
After the workflow completes, verify in the AWS Management Console that the EC2 instances have been deleted.
Secrets

Add the following secrets in your GitHub repository:
AWS_ACCESS_KEY_ID: Your AWS Access Key ID.
AWS_SECRET_ACCESS_KEY: Your AWS Secret Access Key.
To add secrets:
Go to your repository on GitHub.
Navigate to Settings > Secrets and variables > Actions.
Add the secrets with the appropriate names.
How to Trigger Workflows
# Provision Workflow:
Push changes to the main branch to trigger the provisioning workflow automatically.