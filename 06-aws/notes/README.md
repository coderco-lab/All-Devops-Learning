# Notes

This section contains my notes from the AWS module. I will update these as I progress through the lessons and develop my understanding of cloud computing.

# Topic 1: Introduction to AWS and Cloud Computing

## Key Concepts

- Cloud computing provides access to computing resources over the internet.
- AWS allows businesses to run applications without owning physical servers.
- EC2 provides virtual machines for running applications.
- S3 provides cloud storage for files and other data.
- IAM manages access to AWS resources.
- VPC allows users to create their own isolated cloud network.
- CloudWatch monitors application performance and infrastructure.
- AWS uses a pay-as-you-go pricing model.
- AWS Regions are geographical locations containing multiple Availability Zones.

## Commands

| Command | Description |
|---------|-------------|
| `aws --version` | Checks the installed AWS CLI version. |
| `aws configure` | Configures AWS CLI credentials and settings. |
| `aws sts get-caller-identity` | Checks the currently authenticated identity. |
| `aws s3 ls` | Lists available S3 buckets. |
| `aws ec2 describe-instances` | Displays EC2 instances. |
| `aws ec2 describe-vpcs` | Lists available virtual private clouds. |

## Examples

Checking the installed AWS CLI version:

```bash
aws --version
```

Checking which AWS identity is authenticated:

```bash
aws sts get-caller-identity
```

Viewing available S3 buckets:

```bash
aws s3 ls
```

## Security Best Practices

- Enable multi-factor authentication.
- Avoid using the root account for everyday tasks.
- Only provide users with the permissions they need.
- Never share access keys or upload credentials to GitHub.
- Regularly review access permissions.

## What I Learned

My main takeaway from this topic is understanding the purpose of cloud computing and how AWS services work together.

Before studying AWS, I wanted to understand how businesses manage their applications without relying on physical infrastructure. Learning about services such as EC2, S3 and IAM helped me understand how computing, storage and security are managed in the cloud.

I also learned the importance of managing permissions and monitoring costs when working with cloud resources.

My next step is to develop my practical skills by creating and configuring AWS resources through hands-on exercises.

## Topics to Cover Next

- [ ] AWS account setup
- [ ] IAM users, roles and permissions
- [ ] EC2 instances
- [ ] S3 storage
- [ ] VPC and networking
- [ ] RDS databases
- [ ] ECS and EKS
- [ ] CloudWatch monitoring
- [ ] AWS Lambda
- [ ] Cloud security and cost management
