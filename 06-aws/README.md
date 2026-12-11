# 06 - AWS (Amazon Web Services)

## Overview

This module focuses on learning the fundamentals of AWS and understanding how cloud infrastructure works. My goal is to develop practical cloud computing skills and gain experience with services commonly used in DevOps and cloud engineering.

## Learning Objectives

- Understand AWS account setup and configuration.
- Learn how to manage users and permissions through IAM.
- Create and manage EC2 instances.
- Store and manage files using S3.
- Understand VPCs, subnets and cloud networking.
- Learn how managed databases work through RDS.
- Understand container deployment using ECS and EKS.
- Monitor resources using CloudWatch.
- Develop an understanding of cloud security best practices.

## Folder Structure

```text
06-aws/
├── notes/
├── labs/
└── projects/
```

## Hands-on Projects

- [ ] Launch an EC2 instance and configure security groups.
- [ ] Host a static website using Amazon S3.
- [ ] Create a VPC with public and private subnets.
- [ ] Deploy a containerised application using ECS Fargate.
- [ ] Configure IAM users, roles and permissions.
- [ ] Set up monitoring and billing alerts using CloudWatch.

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
| IAM | Manages users, roles and permissions. |

## Useful AWS CLI Commands

```bash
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
```

## Security Best Practices

- Enable multi-factor authentication (MFA).
- Avoid using the root account for everyday tasks.
- Follow the principle of least privilege.
- Never upload AWS credentials to GitHub.
- Use IAM roles where appropriate.
- Restrict unnecessary public access.
- Regularly review security groups and permissions.

## Cost Management

One of my priorities while learning AWS is understanding how to manage cloud costs and avoid unexpected charges.

- Use Free Tier eligible resources where possible.
- Set up AWS Budgets and billing alerts.
- Delete unused resources after completing labs.
- Check for unused storage volumes and snapshots.
- Monitor spending regularly.
- Use the AWS Pricing Calculator before deploying resources.

## Expected Learning Outcomes

By completing this module, I aim to understand how different AWS services work together to support cloud-based applications.

I want to become more confident in deploying virtual machines, configuring networks, managing permissions and monitoring cloud infrastructure.

These skills will help me build a stronger foundation in cloud computing and prepare me for more advanced DevOps projects involving automation, containers and infrastructure management.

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
