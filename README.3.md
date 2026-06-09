# 🏗️ terraform-aws-infrastructure

Production-grade, modular AWS infrastructure as code using Terraform. Designed for cloud-native microservices platforms running on Amazon EKS.

![Terraform](https://img.shields.io/badge/Terraform-1.6+-7B42BC?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-EKS%20%7C%20VPC%20%7C%20RDS-FF9900?logo=amazonaws)
![License](https://img.shields.io/badge/License-MIT-green)

## 📐 Architecture Overview

```
┌─────────────────────────────────────────────┐
│                  AWS Cloud                   │
│                                             │
│   ┌─────────────── VPC ──────────────────┐  │
│   │  ┌──────────────┐  ┌──────────────┐  │  │
│   │  │ Public Subnet│  │Public Subnet │  │  │
│   │  │  (AZ-1)      │  │  (AZ-2)      │  │  │
│   │  │  [ALB / NAT] │  │  [ALB / NAT] │  │  │
│   │  └──────────────┘  └──────────────┘  │  │
│   │  ┌──────────────┐  ┌──────────────┐  │  │
│   │  │Private Subnet│  │Private Subnet│  │  │
│   │  │  (AZ-1)      │  │  (AZ-2)      │  │  │
│   │  │  [EKS Nodes] │  │  [EKS Nodes] │  │  │
│   │  └──────────────┘  └──────────────┘  │  │
│   │  ┌──────────────┐  ┌──────────────┐  │  │
│   │  │  DB Subnet   │  │  DB Subnet   │  │  │
│   │  │  (AZ-1)      │  │  (AZ-2)      │  │  │
│   │  │    [RDS]     │  │    [RDS]     │  │  │
│   │  └──────────────┘  └──────────────┘  │  │
│   └─────────────────────────────────────-─┘  │
└─────────────────────────────────────────────┘
```

## 📁 Repository Structure

```
terraform-aws-infrastructure/
├── modules/
│   ├── vpc/          # VPC, subnets, route tables, NAT gateways
│   ├── eks/          # EKS cluster, node groups, IRSA
│   ├── rds/          # RDS PostgreSQL with Multi-AZ
│   └── iam/          # IAM roles, policies, OIDC provider
├── environments/
│   ├── dev/          # Dev environment config
│   ├── staging/      # Staging environment config
│   └── prod/         # Production environment config
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Terraform >= 1.6
- AWS CLI configured (`aws configure`)
- kubectl installed

### Deploy Dev Environment

```bash
cd environments/dev
terraform init
terraform plan
terraform apply
```

### Configure kubectl

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name $(terraform output -raw cluster_name)
```

## 📦 Modules

| Module | Description |
|--------|-------------|
| `vpc`  | Multi-AZ VPC with public, private, and DB subnets |
| `eks`  | Managed EKS cluster with autoscaling node groups |
| `rds`  | PostgreSQL RDS with Multi-AZ and automated backups |
| `iam`  | Least-privilege IAM roles with IRSA for EKS pods |

## 🔐 Security Highlights

- Private subnets for all EKS worker nodes
- DB subnets with no internet access
- IAM Least Privilege enforced on all roles
- Secrets managed via AWS Secrets Manager (not hardcoded)
- Security Groups with minimal required ingress rules

## 👤 Author

**Mir Sohel Ali** — [LinkedIn](https://www.linkedin.com/in/mir-sohel-ali-45b7ba2b6) | [GitHub](https://github.com/MirSohelAli)
