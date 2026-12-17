# AWS Jenkins Deployment using Terraform

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)
![Terraform](https://img.shields.io/badge/Terraform-Infrastructure_as_Code-purple?logo=terraform)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-red?logo=jenkins)
![Bash](https://img.shields.io/badge/Bash-Scripting-green?logo=gnubash)

## Project Overview

This project demonstrates the automated deployment of a Jenkins server on AWS EC2 using **Terraform (Infrastructure as Code)**.

The infrastructure is designed to provide public access to the Jenkins web interface while allowing secure SSH administration.

Terraform is used to provision and manage AWS resources, while a Bash script automates the installation and initial configuration of Jenkins on the EC2 instance.

## Architecture

The following diagram illustrates the AWS infrastructure deployed using Terraform.

![AWS Jenkins Infrastructure Architecture](./Project_Topology.webp)

### Architecture Components

| Component | Description |
|---|---|
| AWS VPC | Provides an isolated virtual network |
| Internet Gateway | Enables communication with the internet |
| Public Subnet | Hosts the Jenkins EC2 instance |
| Route Table | Routes internet traffic through the Internet Gateway |
| Security Group | Controls inbound and outbound traffic |
| EC2 Instance | Hosts the Jenkins server |
| Elastic IP | Provides a static public IPv4 address |
| SSH Key Pair | Enables secure remote administration |

### Network Traffic Flow

**1. Jenkins Web Access**

Internet → Elastic IP → Security Group (TCP 8080) → Jenkins EC2 Instance

**2. SSH Administration**

Administrator → Elastic IP → Security Group (TCP 22) → Jenkins EC2 Instance

## Technologies Used

- **Amazon Web Services (AWS)**
- **Terraform**
- **Amazon EC2**
- **Amazon VPC**
- **Internet Gateway**
- **AWS Security Groups**
- **AWS Elastic IP**
- **Bash Scripting**
- **Jenkins**
- **SSH**

## Infrastructure Components

The Terraform configuration provisions the following resources:

1. Custom Virtual Private Cloud (VPC).
2. Internet Gateway attached to the VPC.
3. Public Subnet.
4. Public Route Table.
5. Route Table Association.
6. Security Group with HTTP and SSH access rules.
7. EC2 Instance.
8. SSH Key Pair.
9. Elastic IP allocation and association.
10. Automated Jenkins installation using a Bash script.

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

## Network Security

The Security Group controls access to the Jenkins server.

| Service | Protocol | Port | Access |
|---|---|---:|---|
| Jenkins | TCP | 8080 | Internet |
| SSH | TCP | 22 | Administrator IP |

**Security considerations:**

- SSH access should be restricted to a trusted public IP address.
- AWS credentials must never be committed to GitHub.
- Private SSH keys must never be published.
- Terraform state files must be excluded from version control.
- Jenkins should be protected with HTTPS and appropriate security configurations before production use.

## Prerequisites

Before deploying the infrastructure, ensure that you have:

- An AWS account.
- AWS CLI installed.
- Terraform installed.
- Git installed.
- AWS credentials configured.
- An existing SSH key pair.

## Deployment Guide

### 1. Clone the Repository

```bash
git clone https://github.com/azizbh799-alt/terraform-jenkins-aws.git

cd terraform-jenkins-aws
```

### 2. Configure AWS Credentials

Configure your AWS credentials using:

```bash
aws configure
```

Verify your AWS identity:

```bash
aws sts get-caller-identity
```

### 3. Configure Variables

Configure the required Terraform variables, including your public IP address and SSH public key path.

Example:

```hcl
my_ip = "YOUR_PUBLIC_IP"
public_key_path = "~/.ssh/MyKey.pub"
```

Replace `YOUR_PUBLIC_IP` with your actual public IPv4 address.

### 4. Initialize Terraform

Download the required providers and initialize the working directory:

```bash
terraform init
```

### 5. Format and Validate

Format the Terraform configuration:

```bash
terraform fmt -recursive
```

Validate the configuration:

```bash
terraform validate
```

### 6. Review the Execution Plan

```bash
terraform plan -var="my_ip=YOUR_PUBLIC_IP"
```

Review the resources Terraform will create.

### 7. Deploy the Infrastructure

```bash
terraform apply -var="my_ip=YOUR_PUBLIC_IP"
```

Confirm the deployment by typing:

```text
yes
```

Terraform will provision the AWS infrastructure and trigger the Jenkins installation script.

### 8. Retrieve the Jenkins Public IP

```bash
terraform output -raw Jenkins_server_public_ip
```

### 9. Access Jenkins

Open your browser and navigate to:

```text
http://YOUR_EC2_PUBLIC_IP:8080
```

Wait for the Jenkins installation and initialization to complete.

### 10. Connect to the EC2 Instance using SSH

```bash
ssh -i ~/.ssh/MyKey ubuntu@YOUR_EC2_PUBLIC_IP
```

## Jenkins Initial Configuration

After Jenkins starts successfully:

1. Open the Jenkins web interface.
2. Retrieve the initial administrator password from the EC2 instance if required.
3. Complete the Jenkins setup wizard.
4. Install the suggested plugins.
5. Create your administrator account.

## Cleanup

To avoid unnecessary AWS charges, destroy the infrastructure when it is no longer required.

```bash
terraform destroy -var="my_ip=YOUR_PUBLIC_IP"
```

Confirm the operation when prompted.
## Architecture

<p align="center">
  <img
    src="./Project_Topology.webp"
    alt="AWS Jenkins Deployment Architecture"
    width="100%"
  />
</p>

## Learning Objectives

Through this project, I practiced:

- Infrastructure as Code (IaC) with Terraform.
- AWS networking and VPC architecture.
- Public subnet and Internet Gateway configuration.
- EC2 provisioning and management.
- Security Groups and network access control.
- Elastic IP allocation and association.
- SSH-based remote administration.
- Bash scripting and automated software installation.
- Cloud infrastructure deployment and lifecycle management.

## Author

**Med Aziz Becheikh**

Cloud Computing | DevOps | Infrastructure Automation

- GitHub: [azizbh799-alt](https://github.com/azizbh799-alt)
- LinkedIn: [Med Aziz Becheikh](https://www.linkedin.com/in/azizbechikh/)

---

⭐ If you find this project useful, feel free to explore the repository!