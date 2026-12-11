# 06 - AWS (Amazon Web Services)

## Overview

This module focuses on developing my understanding of AWS and cloud computing. My goal is to gain practical experience with cloud infrastructure and learn how AWS services are used in DevOps and cloud engineering.

## Learning Objectives

- Understand AWS account setup and configuration.
- Manage users, roles and permissions through IAM.
- Launch and manage EC2 instances.
- Store and manage files using S3.
- Understand VPCs, subnets and cloud networking.
- Learn how managed databases work through RDS.
- Deploy containers using ECS and EKS.
- Monitor cloud resources using CloudWatch.
- Understand cloud security and cost management.

## Folder Structure

```text
06-aws/
├── notes/
├── labs/
└── projects/
```

## Module Navigation

- [Notes](./notes/) - My learning notes and key concepts.
- [Labs](./labs/) - Practical exercises and results.
- [Projects](./projects/) - Hands-on AWS projects.

## Hands-on Projects

- [ ] Launch an EC2 instance and configure security groups.
- [ ] Host a static website using Amazon S3.
- [ ] Create a VPC with public and private subnets.
- [ ] Deploy a containerised application using ECS Fargate.
- [ ] Configure IAM users, roles and permissions.
- [ ] Set up monitoring using CloudWatch.
- [ ] Configure AWS Budgets and billing alerts.

## Key AWS Services

| Service | Purpose |
|---------|---------|
| EC2 | Creates and manages virtual machines. |
| S3 | Stores files and objects in the cloud. |
| VPC | Creates isolated cloud networks. |
| RDS | Provides managed relational databases. |
| ECS | Runs and manages containers. |
| EKS | Provides managed Kubernetes environments. |
| Lambda | Runs code without managing servers. |
| CloudWatch | Monitors resources, metrics and logs. |
| IAM | Manages identities, roles and permissions. |
| ECR | Stores and manages container images. |
| Route 53 | Provides DNS and domain management. |

## Useful AWS CLI Commands

```bash
# Check AWS CLI version
aws --version

# Check the currently authenticated AWS identity
aws sts get-caller-identity

# List EC2 instances
aws ec2 describe-instances

# List S3 buckets
aws s3 ls

# Upload a file to an S3 bucket
aws s3 cp file.txt s3://bucket-name/

# View CloudWatch logs
aws logs tail /aws/log-group

# List available VPCs
aws ec2 describe-vpcs

# List IAM users
aws iam list-users

# List available subnets
aws ec2 describe-subnets

# List security groups
aws ec2 describe-security-groups

# List RDS databases
aws rds describe-db-instances

# List ECS clusters
aws ecs list-clusters
```

## Security Best Practices

- Enable multi-factor authentication (MFA).
- Avoid using the root account for everyday tasks.
- Follow the principle of least privilege.
- Never upload AWS credentials to GitHub.
- Use temporary credentials and IAM roles where appropriate.
- Restrict unnecessary public access.
- Regularly review security groups and permissions.
- Keep sensitive information out of configuration files.

## Cost Management

An important part of learning AWS is understanding how to manage resources without generating unnecessary costs.

- Use Free Tier eligible resources where possible.
- Set up AWS Budgets and billing alerts.
- Delete unused resources after completing labs.
- Check for unused storage volumes and snapshots.
- Monitor spending regularly.
- Use the AWS Pricing Calculator before deploying resources.
- Review resource pricing before starting new projects.

## Learning Progress

| Topic | Status |
|-------|--------|
| Introduction to AWS | In Progress |
| AWS CLI | Not Started |
| IAM | Not Started |
| EC2 | Not Started |
| S3 | Not Started |
| VPC and Networking | Not Started |
| RDS | Not Started |
| ECS and EKS | Not Started |
| Lambda | Not Started |
| CloudWatch | Not Started |
| Security and Cost Management | Not Started |

## Expected Learning Outcomes

By completing this module, I want to understand how different AWS services work together to support cloud-based applications.

My main goal is to become more comfortable deploying virtual machines, configuring networks, managing permissions and troubleshooting cloud infrastructure.

I also want to understand why certain services are used in different situations rather than simply memorising commands.

The knowledge and experience gained from this module will support my progress towards more advanced DevOps topics, including Docker, Kubernetes, Terraform and CI/CD pipelines.

## Resources

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Skill Builder](https://skillbuilder.aws/)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

## Module Status

- Status: In Progress
- Level: Beginner
- Focus: Cloud Computing and DevOps
