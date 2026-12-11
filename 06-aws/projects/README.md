# Projects

This section documents my hands-on AWS projects. The purpose of these projects is to put my theoretical knowledge into practice and develop my confidence working with cloud infrastructure.

## Project Structure

Each project will follow a similar structure:

```text
project-name/
├── README.md
├── script.sh
└── examples/
```

## Project 1: Deploy an EC2 Instance

### Objective

Learn how to launch and configure a virtual machine within AWS and connect to the instance using SSH.

### Tasks

- [ ] Launch an EC2 instance.
- [ ] Configure a security group.
- [ ] Generate an SSH key pair.
- [ ] Connect to the instance using SSH.
- [ ] Install an Apache web server.
- [ ] Test the web server in a browser.
- [ ] Terminate the instance when finished.

### Skills Developed

- Virtual machine management.
- Linux administration.
- Cloud security.
- SSH connectivity.

## Project 2: Host a Static Website on S3

### Objective

Understand how AWS provides cloud storage and how S3 supports static website hosting.

### Tasks

- [ ] Create an S3 bucket.
- [ ] Create a basic HTML webpage.
- [ ] Upload website files.
- [ ] Configure static website hosting.
- [ ] Review bucket permissions.
- [ ] Test the website.
- [ ] Delete unused resources.

### Skills Developed

- Cloud storage management.
- Website hosting.
- AWS CLI commands.
- Access management.

## Project 3: Build a Custom VPC

### Objective

Develop my understanding of cloud networking by creating an isolated network with public and private subnets.

### Tasks

- [ ] Create a custom VPC.
- [ ] Create public and private subnets.
- [ ] Configure an internet gateway.
- [ ] Configure route tables.
- [ ] Launch an EC2 instance.
- [ ] Test network connectivity.
- [ ] Remove resources after testing.

### Skills Developed

- Cloud networking.
- IP addressing.
- Network segmentation.
- Routing and security.

## Project 4: Deploy a Container Using ECS Fargate

### Objective

Learn how to deploy a containerised application without managing the underlying servers.

### Tasks

- [ ] Create a basic Docker application.
- [ ] Build a Docker image.
- [ ] Create an Amazon ECR repository.
- [ ] Push the image to ECR.
- [ ] Create an ECS cluster.
- [ ] Configure a task definition.
- [ ] Deploy the application using Fargate.
- [ ] Test the deployment.
- [ ] Remove unused resources.

### Skills Developed

- Docker.
- Container deployment.
- Container registries.
- Cloud application management.

## Project 5: AWS Monitoring and Security

### Objective

Understand how to monitor cloud infrastructure and manage access securely.

### Tasks

- [ ] Configure IAM roles and permissions.
- [ ] Enable multi-factor authentication.
- [ ] Monitor EC2 metrics using CloudWatch.
- [ ] Create a CloudWatch alarm.
- [ ] Configure AWS billing alerts.
- [ ] Review security permissions.

### Skills Developed

- Cloud monitoring.
- Identity and access management.
- Infrastructure security.
- Cost management.

## Project Progress

| Project | Status |
|---------|--------|
| EC2 Instance Deployment | Not Started |
| S3 Static Website | Not Started |
| Custom VPC | Not Started |
| ECS Fargate Deployment | Not Started |
| AWS Monitoring and Security | Not Started |

## Personal Goals

Through these projects, I want to improve my practical understanding of AWS rather than relying solely on theoretical knowledge.

My main goal is to become confident in deploying, managing, securing and troubleshooting cloud infrastructure independently.

I will document my progress, challenges, commands and results as I complete each project.

## Good Practices

- Never commit AWS credentials or private keys to GitHub.
- Monitor resource costs regularly.
- Follow the principle of least privilege.
- Remove unused resources after completing projects.
- Document errors and how I resolved them.
- Include screenshots of successful deployments where appropriate.
