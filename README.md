# Terraform Beginner Project - Week 7 Classwork

## Overview

This project demonstrates how to use Terraform to provision AWS infrastructure, including EC2 instances, S3 buckets, security groups, and VPC networking.

## Tools used
- Terraform
- AWS
- VIsual Studio Code
- Kali Linux

## Project Structure
task-1-ec2 → EC2 instance <br>
task-2-s3 → S3 bucket with versioning <br>
task-3-security-group → Secure access rules <br>
task-4-vpc → Custom network <br>
task-5-ec2-vpc → EC2 inside VPC <br>

## Task 1 - Provision an EC2 Instance with Terraform
Question: <br>
 Using Terraform, create an AWS EC2 instance in a chosen region.
### Requirements:
- Configure the AWS provider
- Use a valid Linux AMI
- Create 1 EC2 instance
- Specify instance type as `t2.micro`
- Add tags:<br>
    Name = terraform-web-server <br>
    Environment = dev <br>

### What students should submit:<br>
- `main.tf`
- Screenshot of terraform init, terraform plan, and terraform apply
- Screenshot from AWS Console showing the EC2 instance
- Short explanation of the purpose of provider, resource, and tags

## Task 2 - Create an S3 Bucket for Application Backups

Question:<br>
- Write a Terraform configuration to create an S3 bucket for storing application backup files.

### Requirements:
- Bucket name must be globally unique
- Enable bucket versioning
- Add tags: <br>
    Name = app-backup-bucket <br>
    Owner = student-name
- Output the bucket name after apply

### What students should submit:
- Terraform files
- Screenshot showing successful bucket creation
- Screenshot showing versioning enabled
- Explanation of why versioning is useful

### Task 3 - Build a Secure Security Group for a Web Server

Question:
- Using Terraform, create a security group for a web application server.
### Requirements:
- Allow inbound:
- HTTP on port 80 from anywhere
- SSH on port 22 only from a specific IP range you define
- Allow all outbound traffic
- Tag the security group appropriately
- Name it `terraform-web-sg`

### What students should submit
- Terraform files
- Screenshot of the security group rules in AWS
- Short explanation of why allowing SSH from 0.0.0.0/0 is bad practice

## Task 4 - Provision a Simple VPC Network
Question:
- Use Terraform to provision a basic AWS network for an application.

### Requirements:
- Create a VPC with CIDR block 10.0.0.0/16
- Create 1 public subnet with CIDR block 10.0.1.0/24
- Create and attach an Internet Gateway
- Create a route table and associate it with the subnet
- Add tags to all resources

### What students should submit:
- Terraform files
- Screenshot of the VPC, subnet, and route table in AWS Console
- Short explanation of the role of: <br>
VPC <br>
subnet <br>
Internet Gateway <br>
route table

## Task 5 - Deploy an EC2 Instance Inside a Custom VPC
Question:
- Using Terraform, deploy an EC2 instance inside the custom VPC you created.

### Requirements:
Reuse or reference: <br>
- the VPC
- public subnet
- security group
- Launch 1 EC2 instance in the public subnet
- Associate a public IP address <br>

Use tags:
- Name = terraform-app-instance
- Output the instance public IP

### What students should submit:
- Full Terraform configuration 
- Screenshot of the EC2 instance details
- Screenshot showing the public IP output
- Brief explanation of how Terraform allows infrastructure to be reused across related resources 

> Do not commit
>> - Do not commit .tfstate files
>>- Use .gitignore for sensitive files <br>
> - **Copy out the folders and configuraion files (.tf) and push to GitHub**

## Conclusion
This project demonstrates how Infrastructure as Code (IaC) using Terraform simplifies cloud resource management. It enables automation, consistency, and scalability when working with AWS services.





 


