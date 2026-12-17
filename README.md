
# AWS Jenkins Deployment using Terraform

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)
![Terraform](https://img.shields.io/badge/Terraform-IaC-purple?logo=terraform)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-red?logo=jenkins)
![Bash](https://img.shields.io/badge/Bash-Scripting-green?logo=gnubash)

## Project Overview

This project demonstrates the automated deployment of a Jenkins server on AWS EC2 using Terraform (Infrastructure as Code).

The infrastructure is designed to provide secure SSH administration and public access to the Jenkins web interface through port 8080.

The entire infrastructure is provisioned automatically using Terraform, while Jenkins is installed through a Bash initialization script.

## Architecture

![AWS Jenkins Architecture](Project_Topology.webp)

## Technologies Used

- **AWS EC2** – Virtual server hosting Jenkins.
- **AWS VPC** – Isolated cloud network.
- **AWS Internet Gateway** – Internet connectivity.
- **AWS Public Subnet** – Public network for the EC2 instance.
- **AWS Security Groups** – Network traffic control.
- **AWS Elastic IP** – Static public IP address.
- **Terraform** – Infrastructure as Code.
- **Bash** – Automated Jenkins installation.
- **Jenkins** – Automation server.

## Infrastructure Components

The Terraform configuration provisions:

1. Custom AWS VPC.
2. Internet Gateway attached to the VPC.
3. Public Subnet.
4. Route Table with an internet route.
5. Security Group with controlled inbound traffic.
6. EC2 instance.
7. SSH Key Pair.
8. Elastic IP association.
9. Automated Jenkins installation.

## Network Security

| Service | Port | Access |
|---|---:|---|
| Jenkins Web Interface | 8080 | Internet |
| SSH | 22 | Restricted to administrator IP |

## Project Structure

```text
terraform-jenkins-aws/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── jenkins_installation.sh
├── Project_Topology.webp
├── README.md
└── .gitignore
```

## Prerequisites

Before deploying the infrastructure, make sure you have:

- An AWS account.
- AWS CLI installed and configured.
- Terraform installed.
- An existing SSH key pair.
- Git installed.

## Deployment Guide

### 1. Clone the Repository

```bash
git clone https://github.com/azizbh799-alt/terraform-jenkins-aws.git

cd terraform-jenkins-aws
```

### 2. Configure AWS Credentials

```bash
aws configure
```

### 3. Initialize Terraform

```bash
terraform init
```

### 4. Format and Validate Configuration

```bash
terraform fmt -recursive

terraform validate
```

### 5. Deploy the Infrastructure

Replace `YOUR_PUBLIC_IP` with your public IP address.

```bash
terraform plan -var="my_ip=YOUR_PUBLIC_IP"

terraform apply -var="my_ip=YOUR_PUBLIC_IP"
```

Confirm the deployment by typing `yes`.

### 6. Access Jenkins

Retrieve the public IP address:

```bash
terraform output -raw Jenkins_server_public_ip
```

Open your browser:

```text
http://YOUR_EC2_PUBLIC_IP:8080
```

### 7. SSH Access

```bash
ssh -i ~/.ssh/MyKey ubuntu@YOUR_EC2_PUBLIC_IP
```

### 8. Destroy Infrastructure

To avoid unnecessary AWS charges, destroy the infrastructure when it is no longer needed:

```bash
terraform destroy -var="my_ip=YOUR_PUBLIC_IP"
```

## Security Considerations

- SSH access should be restricted to a trusted public IP.
- AWS credentials must never be committed to GitHub.
- Private SSH keys must never be published.
- Terraform state files must be excluded from version control.
- Public access to Jenkins should be secured with appropriate authentication and HTTPS before production use.

## Learning Objectives

Through this project, I practiced:

- AWS networking and VPC architecture.
- Infrastructure as Code with Terraform.
- EC2 provisioning and configuration.
- Security Groups and network access control.
- Bash scripting and automated installation.
- Cloud infrastructure deployment and management.

## Author

**Med Aziz Becheikh**

Cloud Computing | DevOps | Infrastructure Automation

GitHub: [@azizbh799-alt](https://github.com/azizbh799-alt)

LinkedIn: [Med Aziz Becheikh](https://www.linkedin.com/in/azizbechikh/)

---

⭐ If you find this project useful, feel free to explore the repository!
