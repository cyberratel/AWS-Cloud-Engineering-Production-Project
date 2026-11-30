# Cloud Engineering Production Portfolio

## 1. Project Overview

This repository represents a complete Cloud Engineering production project built on Amazon Web Services (AWS).

The project demonstrates the development, infrastructure provisioning, deployment, automation, security, monitoring and operation of a Python application across four production architectures:

- **Amazon EC2:** Virtual machine-based deployment.
- **Amazon ECS Fargate:** Container-based deployment.
- **Amazon EKS:** Kubernetes-based deployment.
- **AWS Lambda:** Serverless and event-driven architecture.

The project uses Python for application development, Docker for containerization, Terraform for Infrastructure as Code (IaC), AWS for cloud infrastructure and GitHub Actions for CI/CD automation.

The repository serves as a technical portfolio documenting the complete project, its architecture, infrastructure, implementation, deployment and production operations.

## 2. Repository Structure

The repository is organized into four major directories, each representing a different area of the project.

```text
cloud-engineering-portfolio/
│
├── 01-application/
│
├── 02-infrastructure/
│
├── 03-monitoring-operations/
│
├── 04-deployment-documentation/
│
└── README.md
```

### 01-application/

**Purpose:** Contains the source code and supporting files for the Python application used throughout the project.

This directory represents the application development component of the project.

Contents:

- `app/` – Python application source code and application components.
- `requirements.txt` – Python dependencies required by the application.
- `Dockerfile` – Instructions for building the application's Docker image.
- `README.md` – Application-specific documentation.

### 02-infrastructure/

**Purpose:** Contains the Terraform Infrastructure as Code configurations used to provision and manage AWS infrastructure.

This directory represents the cloud infrastructure and resource provisioning component of the project.

Contents:

- `terraform/` – Terraform configurations for AWS resource provisioning.

The Terraform directory is organized into four infrastructure categories:

**01-networking/**

Contains configurations for VPC, subnets, Internet Gateway, NAT Gateway, route tables, VPC endpoints, Route 53, Application Load Balancer and API Gateway.

**02-compute/**

Contains configurations for EC2, ECS, EKS and Lambda infrastructure, including instances, clusters, services, task definitions, node groups and functions.

**03-messaging-storage/**

Contains configurations for S3, EBS, EFS, RDS, SNS, SQS and DynamoDB resources.

**04-identity-security/**

Contains configurations for IAM, KMS, Secrets Manager, GuardDuty, Security Hub, IAM Access Analyzer, Identity Center and AWS Organizations.

- `README.md` – Infrastructure documentation and explanation of the Terraform directory structure.

### 03-monitoring-operations/

**Purpose:** Contains the configurations, scripts and supporting resources used to monitor, observe, audit and operate the production environments.

This directory represents the production monitoring and operational management component of the project.

Contents:

- `cloudwatch/` – Monitoring metrics, dashboards, logs and alarms.
- `cloudtrail/` – AWS account activity and API audit records.
- `x-ray/` – Application tracing and performance analysis.
- `configuration/` – Monitoring and operational configurations.
- `backup/` – Backup configurations and supporting resources.
- `disaster-recovery/` – Recovery configurations and supporting resources.
- `README.md` – Monitoring and operations documentation.

### 04-deployment-documentation/

**Purpose:** Contains the deployment configurations and complete visual documentation of the project's implementation journey.

This directory represents the deployment, implementation evidence and technical documentation component of the project.

Contents:

- `ci-cd/` – GitHub Actions workflows and automated deployment configurations.
- `docker/` – Docker-related deployment configurations and supporting files.
- `kubernetes/` – Kubernetes manifests and deployment configurations.
- `helm/` – Helm charts and Kubernetes application packaging.
- `documentation/` – Complete project documentation organized into ten implementation phases.

The documentation includes:

- **Videos:** Recorded demonstrations of implementation activities, deployments, configurations and tests.
- **Screenshots:** Visual evidence captured during implementation and deployment.
- **Images:** Architecture diagrams, infrastructure illustrations and other project visuals.
- **README files:** Written explanations accompanying each implementation phase.

## 3. Project Implementation Documentation

The documentation is organized into ten major production implementation phases.

Each phase has its own documentation folder containing written explanations, screenshots, images and video demonstrations of the work completed.

```text
04-deployment-documentation/
│
├── documentation/
│   │
│   ├── phase-01-python-application-development/
│   ├── phase-02-terraform-aws-infrastructure/
│   ├── phase-03-ec2-production-deployment/
│   ├── phase-04-ecs-fargate-deployment/
│   ├── phase-05-eks-kubernetes-deployment/
│   ├── phase-06-serverless-event-driven-architecture/
│   ├── phase-07-cicd-automated-deployment/
│   ├── phase-08-monitoring-observability-troubleshooting/
│   ├── phase-09-aws-security-iam-governance/
│   └── phase-10-backup-disaster-recovery-business-continuity/
│
└── README.md
```

### The Ten Production Implementation Phases

**Phase 01 – Python Application Development**

Documents the development of the Python application, application configuration, dependencies, health checks, logging, database integration, secrets management and Docker containerization.

**Phase 02 – Terraform and AWS Infrastructure**

Documents the provisioning of AWS infrastructure using Terraform, including networking, compute, storage, databases, messaging, security and shared production resources.

**Phase 03 – EC2 Production Deployment**

Documents deploying and operating the Python application on Amazon EC2, including Docker, ECR, EBS, EFS, RDS, load balancing, Auto Scaling and production validation.

**Phase 04 – ECS Fargate Deployment**

Documents deploying the containerized application using Amazon ECS with Fargate, including clusters, task definitions, services, IAM roles, ECR, EFS, load balancing and service scaling.

**Phase 05 – EKS Kubernetes Deployment**

Documents deploying the application on Amazon EKS using Kubernetes, including clusters, worker nodes, namespaces, deployments, services, ingress, persistent storage, Helm and autoscaling.

**Phase 06 – Serverless Event-Driven Architecture**

Documents the implementation of the AWS serverless architecture using Lambda, API Gateway, SNS, SQS, EventBridge, DynamoDB and other supporting services.

**Phase 07 – CI/CD Automated Deployment**

Documents the implementation of automated application and infrastructure deployment using GitHub Actions, Terraform, AWS IAM, OpenID Connect (OIDC) and deployment workflows.

**Phase 08 – Monitoring, Observability and Troubleshooting**

Documents production monitoring, application logging, metrics, dashboards, alarms, distributed tracing, auditing, performance analysis, incident investigation and troubleshooting using AWS monitoring services.

**Phase 09 – AWS Security, IAM and Governance**

Documents identity and access management, least-privilege permissions, IAM roles, policies, encryption, secrets management, security monitoring, compliance and centralized AWS governance.

**Phase 10 – Backup, Disaster Recovery and Business Continuity**

Documents backup strategies, recovery procedures, data restoration, infrastructure recovery, disaster recovery planning, Recovery Point Objectives (RPO), Recovery Time Objectives (RTO) and business continuity testing.

## 4. Project Documentation and Visual Evidence

The project documentation is designed to provide visual evidence of the complete production implementation journey.

Each of the ten phases contains supporting documentation in three visual formats:

| Documentation Type | Purpose |
|---|---|
| Videos | Demonstrate actual implementation activities, configurations, deployments and tests. |
| Screenshots | Provide visual evidence of AWS resources, Terraform configurations, application deployments, terminal outputs and successful tests. |
| Images | Present architecture diagrams, infrastructure relationships, deployment layouts and technical illustrations. |

Each phase has its own documentation, allowing visitors to understand what was implemented, how the components fit together and the results achieved.

The videos and screenshots serve as evidence of the practical work performed throughout the project rather than simply describing the intended implementation.

## 5. Overall Project Scope

This repository brings together four major areas of Cloud Engineering:

1. **Application Development:** Building and preparing a Python application for production.
2. **Infrastructure Engineering:** Designing and provisioning AWS infrastructure using Terraform.
3. **Production Deployment:** Deploying the same application across EC2, ECS Fargate, EKS and Lambda.
4. **Production Operations:** Implementing CI/CD, monitoring, observability, security, governance, backup and disaster recovery.

## 6. Project Objective

The objective of this repository is to demonstrate a complete production-oriented Cloud Engineering project through actual implementation, infrastructure configurations, deployment architectures, technical documentation and visual evidence.

It serves as a portfolio of the practical engineering work involved in developing, provisioning, deploying, securing, monitoring and maintaining cloud-based production applications on AWS.
