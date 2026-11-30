# Cloud Engineering Production Portfolio

## Project Overview

This repository contains a Cloud Engineering portfolio focused on building, deploying, securing, monitoring and operating production-grade cloud applications on Amazon Web Services (AWS).

The project uses a single Python application deployed across four different AWS production environments:

1. Amazon EC2 – Virtual Machine Production
2. Amazon ECS – Container Production
3. Amazon EKS – Kubernetes Production
4. AWS Lambda – Serverless Production

The objective is to demonstrate practical Cloud Engineering skills across infrastructure provisioning, application deployment, containerization, networking, identity and security, monitoring, observability, troubleshooting, backup and disaster recovery.

## Repository Structure

```text
cloud-engineering-portfolio/
│
├── 01-application/(.py, .txt, .md)
│   ├── app/
│   ├── requirements.txt
│   ├── Dockerfile
│   └── README.md
│
├── 02-infrastructure/(.tf, .tfvars, .tfstate, .md)
│   │
│   ├── terraform/
│   │   │
│   │   ├── 01-networking/
│   │   │   ├── vpc/
│   │   │   ├── vpc-endpoints/
│   │   │   ├── route53/
│   │   │   ├── alb/
│   │   │   └── api-gateway/
│   │   │
│   │   ├── 02-compute/
│   │   │   ├── ec2/
│   │   │   │   ├── instances/
│   │   │   │   ├── launch-templates/
│   │   │   │   └── autoscaling/
│   │   │   │
│   │   │   ├── ecs/
│   │   │   │   ├── clusters/
│   │   │   │   ├── services/
│   │   │   │   ├── task-definitions/
│   │   │   │   └── fargate/
│   │   │   │
│   │   │   ├── eks/
│   │   │   │   ├── clusters/
│   │   │   │   └── node-groups/
│   │   │   │
│   │   │   └── lambda/
│   │   │       ├── functions/
│   │   │       └── permissions/
│   │   │
│   │   ├── 03-messaging-storage/
│   │   │   ├── s3/
│   │   │   ├── ebs/
│   │   │   ├── efs/
│   │   │   ├── rds/
│   │   │   ├── sns/
│   │   │   ├── sqs/
│   │   │   └── dynamodb/
│   │   │
│   │   └── 04-identity-security/
│   │       ├── iam/
│   │       ├── kms/
│   │       ├── secrets-manager/
│   │       ├── guardduty/
│   │       ├── security-hub/
│   │       ├── access-analyzer/
│   │       ├── identity-center/
│   │       └── organizations/
│   │
│   └── README.md
│
├── 03-monitoring-operations/(.json, .sh, .py, .md)
│   ├── cloudwatch/
│   ├── cloudtrail/
│   ├── x-ray/
│   ├── configuration/
│   ├── backup/
│   ├── disaster-recovery/
│   └── README.md
│
└── 04-deployment-documentation/(.yaml, .yml, .md, .mp4, .png, .jpg)
    ├── ci-cd/
    ├── docker/
    ├── kubernetes/
    ├── helm/
    ├── documentation/
    └── README.md
```

---

# Project Implementation Workflow

## PHASE 1 — Development Environment and Python Application

### 1.1 Install and configure development tools

1. Install Python.
2. Install VS Code.
3. Install Git.
4. Install Docker Desktop.
5. Install Terraform.
6. Install AWS CLI.
7. Configure AWS CLI.
8. Verify AWS CLI authentication.
9. Configure Git.
10. Connect VS Code to GitHub.
11. Verify Docker.
12. Verify Terraform.
13. Verify Python.
14. Verify GitHub connectivity.

### 1.2 Develop the Python application

1. Create project directory.
2. Create Python application.
3. Create requirements file.
4. Configure application environment variables.
5. Configure health-check endpoint.
6. Configure application logging.
7. Configure error handling.
8. Configure database integration.
9. Configure Secrets Manager integration.
10. Configure persistent storage integration.
11. Test application functionality locally.

### 1.3 Containerize the application

1. Create Dockerfile.
2. Configure image dependencies.
3. Configure application startup command.
4. Build Docker image.
5. Run Docker container locally.
6. Test application inside Docker.
7. Verify health checks.
8. Verify application logging.
9. Test container restart.
10. Prepare application for EC2, ECS and EKS deployments.

### 1.4 Prepare project repository

1. Create GitHub repository.
2. Create repository directory structure.
3. Initialize Git.
4. Create `.gitignore`.
5. Create README files.
6. Add application files.
7. Add Dockerfile.
8. Add requirements file.
9. Commit project files.
10. Push project to GitHub.

---

## PHASE 2 — Terraform Foundation

### 2.1 Configure Terraform

1. Configure Terraform version requirements.
2. Configure AWS provider.
3. Configure AWS region.
4. Configure Terraform variables.
5. Configure Terraform outputs.
6. Configure resource naming.
7. Configure environment variables.
8. Configure Terraform state management.

### 2.2 Bootstrap Terraform remote state

1. Create S3 bucket for Terraform state.
2. Enable bucket versioning.
3. Configure encryption.
4. Configure bucket access restrictions.
5. Configure state locking using S3 lockfiles.
6. Configure Terraform backend.
7. Initialize Terraform.
8. Verify remote state storage.

### 2.3 Configure Terraform workflow

1. Configure Terraform initialization.
2. Configure formatting.
3. Configure validation.
4. Configure plan.
5. Configure apply.
6. Configure destroy.
7. Test Terraform initialization.
8. Test Terraform validation.
9. Test Terraform plan.
10. Verify state management.

---

## PHASE 3 — GitHub Actions and CI/CD Authentication

### 3.1 Configure deployment authentication

1. Create IAM deployment role.
2. Configure GitHub Actions OIDC identity provider.
3. Configure IAM trust policy.
4. Restrict repository access in trust policy.
5. Configure Terraform deployment permissions.
6. Configure required AWS service permissions.
7. Verify OIDC authentication.

### 3.2 Create GitHub Actions workflow

1. Create workflow directory.
2. Create workflow files.
3. Configure workflow triggers.
4. Configure GitHub Actions permissions.
5. Configure OIDC authentication.
6. Configure AWS credentials.
7. Configure Terraform initialization.
8. Configure formatting checks.
9. Configure validation.
10. Configure Terraform plan.
11. Configure Terraform apply.

### 3.3 Test CI/CD

1. Push workflow files.
2. Trigger GitHub Actions.
3. Verify authentication.
4. Verify Terraform initialization.
5. Verify validation.
6. Verify Terraform plan.
7. Test infrastructure deployment.
8. Verify successful deployment.

---

## PHASE 4 — Terraform Networking Infrastructure

### 4.1 Configure shared VPC infrastructure

1. Create VPC.
2. Configure CIDR block.
3. Enable DNS support.
4. Enable DNS hostnames.
5. Create public subnets.
6. Create private application subnets.
7. Create private database subnets.
8. Distribute subnets across Availability Zones.

### 4.2 Configure internet connectivity

1. Create Internet Gateway.
2. Attach Internet Gateway.
3. Create public route tables.
4. Configure public routes.
5. Associate public subnets.
6. Create NAT Gateway.
7. Allocate Elastic IP.
8. Create private application route tables.
9. Configure private outbound routes.
10. Create database route tables.
11. Verify subnet routing.

### 4.3 Configure network security

1. Create application security groups.
2. Create database security groups.
3. Create EFS security group.
4. Create ALB security group.
5. Create VPC endpoint security group.
6. Configure inbound rules.
7. Configure outbound rules.
8. Restrict RDS access.
9. Restrict EFS access.
10. Verify network security.

### 4.4 Configure VPC Endpoints

1. Create S3 Gateway Endpoint.
2. Create ECR API Endpoint.
3. Create ECR Docker Endpoint.
4. Create Secrets Manager Endpoint.
5. Create CloudWatch Logs Endpoint.
6. Create Systems Manager Endpoint.
7. Configure endpoint security groups.
8. Configure endpoint policies.
9. Verify private connectivity.

### 4.5 Configure Route 53

1. Create hosted zone.
2. Configure domain name servers.
3. Verify DNS delegation.
4. Prepare EC2 DNS records.
5. Prepare ECS DNS records.
6. Prepare EKS DNS records.
7. Prepare Lambda API domain configuration.

### 4.6 Configure Application Load Balancer

For EC2, ECS and EKS:

1. Create ALB.
2. Configure ALB scheme.
3. Configure networking.
4. Select public subnets.
5. Configure ALB security group.
6. Create Target Groups.
7. Configure health checks.
8. Create HTTP listener.
9. Create HTTPS listener.
10. Attach ACM certificate.
11. Configure HTTP-to-HTTPS redirect.
12. Verify ALB configuration.

### 4.7 Configure API Gateway

For Lambda:

1. Create API Gateway.
2. Configure API resources and routes.
3. Configure HTTP methods.
4. Configure Lambda integration.
5. Configure API permissions.
6. Configure stages.
7. Configure deployment.
8. Verify API endpoints.

---

## PHASE 5 — Terraform Compute Infrastructure

### 5.1 EC2 Production

1. Create EC2 instances.
2. Configure AMI.
3. Configure instance types.
4. Configure private subnet networking.
5. Configure security groups.
6. Attach IAM instance profile.
7. Configure User Data.
8. Configure EBS root volume.
9. Create Launch Templates.
10. Configure AMI in Launch Templates.
11. Configure instance parameters.
12. Create Auto Scaling Groups.
13. Configure desired, minimum and maximum capacity.
14. Attach ALB Target Group.
15. Configure scaling policies.
16. Verify EC2 infrastructure.

### 5.2 ECS Production

1. Create ECS cluster.
2. Configure ECS networking.
3. Configure ECS IAM roles.
4. Configure task execution role.
5. Configure task role.
6. Create task definitions.
7. Configure Fargate launch type.
8. Configure container image from ECR.
9. Configure CPU and memory.
10. Configure environment variables.
11. Configure Secrets Manager integration.
12. Configure RDS connectivity.
13. Configure EFS integration.
14. Configure CloudWatch logging.
15. Create ECS service.
16. Attach ECS service to ALB Target Group.
17. Configure ECS service scaling.
18. Verify ECS infrastructure.

### 5.3 EKS Production

1. Create EKS cluster.
2. Configure cluster networking.
3. Configure cluster endpoint access.
4. Configure security groups.
5. Create managed node groups.
6. Configure worker node instance types.
7. Configure worker node IAM roles.
8. Configure EKS access management.
9. Configure Kubernetes IAM permissions.
10. Verify cluster provisioning.
11. Verify worker node registration.

### 5.4 Lambda Production

1. Create Lambda execution IAM role.
2. Configure Lambda execution permissions.
3. Create Lambda functions.
4. Configure Python runtime.
5. Configure function memory.
6. Configure function timeout.
7. Configure environment variables.
8. Configure Secrets Manager access.
9. Configure VPC connectivity where required.
10. Configure API Gateway integration.
11. Configure Lambda permissions.
12. Verify function deployment.
13. Test Lambda execution.

---

## PHASE 6 — Terraform Messaging and Storage Infrastructure

### 6.1 Configure shared storage

1. Create S3 buckets.
2. Configure S3 encryption.
3. Configure S3 versioning.
4. Configure bucket access policies.
5. Create EBS volumes.
6. Configure EBS encryption.
7. Create EFS filesystem.
8. Configure EFS encryption.
9. Create EFS mount targets.
10. Configure EFS security groups.
11. Verify storage availability.

### 6.2 Configure RDS

1. Create RDS subnet group.
2. Configure database security group.
3. Configure database engine.
4. Configure instance specifications.
5. Configure database storage.
6. Configure encryption.
7. Configure backup settings.
8. Create RDS instance.
9. Configure database.
10. Verify database availability.
11. Verify private connectivity.

### 6.3 Configure Secrets Manager

1. Create database secret.
2. Configure RDS credentials.
3. Store credentials in Secrets Manager.
4. Configure secret encryption.
5. Configure IAM access permissions.
6. Configure secret access policies.
7. Verify application access.

### 6.4 Configure messaging services

For EC2, ECS and EKS:

1. Create SNS topics.
2. Configure SNS subscriptions.
3. Create SQS queues.
4. Configure queue policies.
5. Configure application permissions.
6. Verify messaging integration.

For Lambda:

1. Configure SNS integration.
2. Configure SQS integration.
3. Configure DynamoDB.
4. Configure Kinesis Data Streams.
5. Configure event-driven integrations.
6. Verify event processing.

---

## PHASE 7 — Terraform Identity and Security Infrastructure

### 7.1 Configure IAM

1. Create IAM roles.
2. Configure IAM policies.
3. Configure EC2 instance permissions.
4. Configure ECS task permissions.
5. Configure EKS workload permissions.
6. Configure Lambda execution permissions.
7. Configure least-privilege access.
8. Verify IAM permissions.

### 7.2 Configure encryption and secrets

1. Configure KMS.
2. Create encryption keys.
3. Configure key policies.
4. Configure Secrets Manager.
5. Configure secret access policies.
6. Verify encryption and access.

### 7.3 Configure centralized security

1. Configure AWS Organizations.
2. Configure IAM Identity Center.
3. Configure IAM Access Analyzer.
4. Configure GuardDuty.
5. Configure Security Hub.
6. Configure security policies.
7. Verify security configuration.

---

## PHASE 8 — EC2 Production Deployment

1. Configure EC2 operating environment.
2. Connect using Systems Manager.
3. Install Docker and Python.
4. Configure EBS mounting.
5. Configure EFS mounting.
6. Authenticate EC2 to ECR.
7. Pull application image.
8. Configure application environment variables.
9. Configure RDS connectivity.
10. Configure Secrets Manager access.
11. Start application container.
12. Verify application health.
13. Test database connectivity.
14. Test persistent storage.
15. Register EC2 with ALB Target Group.
16. Create application AMI.
17. Configure Launch Template.
18. Configure Auto Scaling Group.
19. Test scale-out and scale-in.
20. Verify production availability.

---

## PHASE 9 — ECS Production Deployment

1. Verify ECS cluster.
2. Verify ECS IAM roles.
3. Configure task definitions.
4. Configure Fargate.
5. Configure ECR image.
6. Configure environment variables.
7. Configure Secrets Manager.
8. Configure RDS connectivity.
9. Configure EFS volumes.
10. Configure CloudWatch logging.
11. Create ECS service.
12. Attach ALB Target Group.
13. Configure service Auto Scaling.
14. Verify task health.
15. Test application through ALB.
16. Test scaling.
17. Test container replacement.
18. Test deployment rollback.
19. Verify production availability.

---

## PHASE 10 — EKS Production Deployment

### 10.1 Configure Kubernetes environment

1. Configure kubectl.
2. Install Helm.
3. Connect to EKS cluster.
4. Verify worker nodes.
5. Configure Kubernetes namespaces.
6. Configure Kubernetes RBAC.
7. Configure service accounts.
8. Configure IAM Roles for Service Accounts or EKS Pod Identity.

### 10.2 Configure Kubernetes infrastructure

1. Install AWS Load Balancer Controller.
2. Configure EFS CSI driver.
3. Configure EBS CSI driver.
4. Configure Kubernetes storage classes.
5. Configure persistent volumes.
6. Configure persistent volume claims.
7. Verify infrastructure components.

### 10.3 Deploy application

1. Create Kubernetes Deployment.
2. Configure ECR image.
3. Configure replica count.
4. Configure resource requests and limits.
5. Configure environment variables.
6. Configure RDS connectivity.
7. Configure EFS integration.
8. Configure Secrets Manager integration.
9. Configure health probes.
10. Deploy application.
11. Verify pod health.
12. Verify application availability.

### 10.4 Configure application traffic and scaling

1. Create Kubernetes Service.
2. Create Kubernetes Ingress.
3. Configure AWS Load Balancer Controller.
4. Configure ALB routing.
5. Configure HTTPS.
6. Configure Horizontal Pod Autoscaler.
7. Configure node scaling.
8. Test pod scaling.
9. Test node scaling.
10. Test deployment rollback.
11. Verify production availability.

---

## PHASE 11 — Lambda Serverless Production Deployment

### 11.1 Configure Lambda application

1. Prepare Python Lambda functions.
2. Configure Lambda dependencies.
3. Configure deployment packages.
4. Configure environment variables.
5. Configure execution roles.
6. Configure Secrets Manager integration.
7. Configure database connectivity.
8. Deploy Lambda functions.
9. Verify function execution.

### 11.2 Configure API Gateway

1. Configure API resources and routes.
2. Configure HTTP methods.
3. Integrate API Gateway with Lambda.
4. Configure Lambda invocation permissions.
5. Configure API stages.
6. Configure custom domain if required.
7. Configure Route 53 DNS.
8. Verify API endpoints.

### 11.3 Configure event-driven architecture

1. Configure SNS integration.
2. Configure SQS integration.
3. Configure DynamoDB.
4. Configure Kinesis Data Streams.
5. Configure event triggers.
6. Configure event processing permissions.
7. Test event-driven execution.
8. Verify message processing.

### 11.4 Test Lambda production

1. Test Lambda execution.
2. Test API Gateway requests.
3. Test database connectivity.
4. Test Secrets Manager access.
5. Test S3 integration.
6. Test DynamoDB operations.
7. Test SNS and SQS integrations.
8. Test Kinesis event processing.
9. Verify application logging.
10. Verify production availability.

---

## PHASE 12 — Domain, HTTPS and Production Traffic Validation

### 12.1 Configure DNS

1. Configure EC2 DNS records.
2. Configure ECS DNS records.
3. Configure EKS DNS records.
4. Configure Lambda API DNS.
5. Verify DNS resolution.

### 12.2 Configure SSL/TLS

1. Request ACM certificates.
2. Configure DNS validation.
3. Verify certificate issuance.
4. Configure HTTPS listeners for ALB.
5. Configure API Gateway custom domain where required.
6. Verify HTTPS access.

### 12.3 Validate application traffic

1. Test EC2 application endpoint.
2. Test ECS application endpoint.
3. Test EKS application endpoint.
4. Test Lambda API endpoint.
5. Verify application routing.
6. Verify health checks.
7. Verify application availability.

---

## PHASE 13 — Monitoring, Observability and Troubleshooting

### 13.1 Configure CloudWatch

1. Configure CloudWatch metrics.
2. Create dashboards.
3. Create alarms.
4. Configure EC2 monitoring.
5. Configure ECS monitoring.
6. Configure EKS monitoring.
7. Configure Lambda monitoring.
8. Configure RDS monitoring.
9. Configure application logging.
10. Configure notifications and alerts.

### 13.2 Configure CloudTrail and AWS Config

1. Configure CloudTrail.
2. Configure event logging.
3. Configure AWS Config.
4. Configure configuration recording.
5. Configure compliance monitoring.
6. Verify audit trails.

### 13.3 Configure AWS X-Ray

1. Configure X-Ray.
2. Enable application tracing.
3. Configure tracing for supported application components.
4. Monitor application requests.
5. Investigate application errors.
6. Analyze request performance.

### 13.4 Production troubleshooting

1. Investigate failed deployments.
2. Troubleshoot network connectivity.
3. Investigate application errors.
4. Investigate database connectivity.
5. Investigate IAM permission failures.
6. Investigate storage mounting failures.
7. Investigate container failures.
8. Investigate Kubernetes pod failures.
9. Investigate Lambda execution failures.
10. Investigate API Gateway errors.
11. Investigate failed health checks.
12. Document incident reports.

---

## PHASE 14 — Backup and Disaster Recovery

### 14.1 Configure AWS Backup

1. Create backup vault.
2. Configure encryption.
3. Create backup plans.
4. Configure backup schedules.
5. Configure retention policies.
6. Configure resource assignments.
7. Verify backup configuration.

### 14.2 Configure resource backups

1. Configure EBS snapshots.
2. Configure RDS automated backups.
3. Configure RDS snapshots.
4. Configure EFS backups.
5. Configure S3 versioning.
6. Configure S3 replication.
7. Configure DynamoDB backups.
8. Verify backup completion.

### 14.3 Configure disaster recovery

1. Understand Recovery Point Objectives (RPO).
2. Understand Recovery Time Objectives (RTO).
3. Configure recovery procedures.
4. Configure Route 53 failover where applicable.
5. Understand AWS Elastic Disaster Recovery.
6. Document recovery procedures.

### 14.4 Test disaster recovery

1. Simulate infrastructure failure.
2. Restore EBS from snapshots.
3. Restore RDS from backups.
4. Restore EFS data.
5. Restore application infrastructure.
6. Verify database recovery.
7. Verify storage recovery.
8. Verify application recovery.
9. Document recovery results.

---

## PHASE 15 — Final Production Validation and Documentation

### 15.1 EC2 validation

1. Verify application deployment.
2. Verify EC2 health.
3. Verify Auto Scaling.
4. Verify database connectivity.
5. Verify Secrets Manager access.
6. Verify EBS and EFS access.
7. Verify ALB routing.
8. Verify domain and HTTPS.
9. Verify monitoring and alerts.

### 15.2 ECS validation

1. Verify ECS cluster.
2. Verify task health.
3. Verify service deployment.
4. Verify service Auto Scaling.
5. Verify database connectivity.
6. Verify EFS access.
7. Verify ALB routing.
8. Verify domain and HTTPS.
9. Verify deployment rollback.
10. Verify monitoring and alerts.

### 15.3 EKS validation

1. Verify cluster health.
2. Verify worker node health.
3. Verify application deployment.
4. Verify pod health.
5. Verify HPA scaling.
6. Verify node scaling.
7. Verify database connectivity.
8. Verify EFS access.
9. Verify Ingress and ALB routing.
10. Verify domain and HTTPS.
11. Verify deployment rollback.
12. Verify monitoring and alerts.

### 15.4 Lambda validation

1. Verify Lambda function deployment.
2. Verify function execution.
3. Verify API Gateway integration.
4. Verify database connectivity.
5. Verify Secrets Manager access.
6. Verify S3 integration.
7. Verify DynamoDB operations.
8. Verify SNS and SQS integrations.
9. Verify Kinesis event processing.
10. Verify monitoring and alerts.

### 15.5 Cross-environment validation

1. Verify the same Python application across all four production environments.
2. Verify database connectivity.
3. Verify secure credentials management.
4. Verify persistent storage functionality where applicable.
5. Verify application health checks.
6. Verify logging and monitoring.
7. Verify traffic routing.
8. Verify scaling.
9. Verify security.
10. Verify recovery procedures.

---

# Final Project Objectives

By completing this project, the portfolio will demonstrate practical experience in:

- Python application development.
- Linux administration.
- Git and GitHub.
- Docker containerization.
- Terraform Infrastructure as Code.
- AWS networking and infrastructure provisioning.
- EC2 production deployment.
- ECS container orchestration.
- EKS Kubernetes orchestration.
- Lambda serverless architecture.
- AWS identity and security management.
- Messaging and storage services.
- CI/CD automation using GitHub Actions.
- CloudWatch monitoring and observability.
- CloudTrail auditing and AWS Config.
- Application tracing using AWS X-Ray.
- Production troubleshooting and incident management.
- AWS Backup and disaster recovery.

## Production Deployment Sequence

1. Python Application Development
2. Terraform Foundation
3. GitHub Actions and CI/CD Authentication
4. Networking Infrastructure
5. Compute, Messaging, Storage and Identity Infrastructure
6. EC2 Production
7. ECS Production
8. EKS Production
9. Lambda Production
10. Domain and HTTPS Configuration
11. Security and Governance
12. Monitoring and Observability
13. Backup and Disaster Recovery
14. Final Production Validation and Documentation

**Final Goal:** Build one Python application and demonstrate four different production deployment architectures on AWS using Terraform, with supporting security, automation, monitoring, troubleshooting and disaster recovery capabilities.
