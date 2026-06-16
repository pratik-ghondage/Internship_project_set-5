# Secure Private Infrastructure Deployment with Bastion Access and IAM Role Based Architecture

## Project Overview

This project demonstrates the implementation of a secure AWS infrastructure following industry-standard security practices. The architecture ensures that application servers remain private and inaccessible directly from the internet. Access to backend servers is provided only through a Bastion Host, and AWS IAM Roles are used instead of access keys to securely access AWS services.

---

# Objective

The main objectives of this project are:

* Deploy application servers in private subnets.
* Prevent direct internet access to backend servers.
* Implement Bastion Host based access.
* Use IAM Roles instead of hardcoded AWS credentials.
* Configure proper network isolation using VPC components.
* Apply the principle of least privilege for resource access.
* Demonstrate secure communication between AWS resources.

---

# Services Used

* Amazon VPC
* Amazon EC2
* Internet Gateway
* NAT Gateway
* Route Tables
* Security Groups
* Amazon S3
* IAM Roles
* Nginx Web Server

---

# Architecture Diagram


Example:


![Architecture Diagram](./Images/architecture-diagram.png)


---

# Architecture Explanation

The infrastructure is deployed inside a custom VPC with separate public and private subnets.

## Public Layer

Contains:

* Bastion Host EC2 Instance
* NAT Gateway
* Internet Gateway

The Bastion Host acts as the only entry point for administrators.

## Private Layer

Contains:

* Application EC2 Server
* Future backend servers

Private instances do not receive public IP addresses.

## Internet Access

* Public resources access the Internet through the Internet Gateway.
* Private resources access the Internet through the NAT Gateway.

## IAM Access

The private EC2 instance uses an IAM Role that grants read-only access to an S3 bucket.

No access keys or secret keys are stored on the server.

---

# Implementation Steps
![](./images/resource%20map.png)
## Step 1: Create VPC

Created a custom VPC:

| Resource   | Value              |
| ---------- | ------------------ |
| VPC Name   | Fintech-Secure-VPC |
| CIDR Block | 10.0.0.0/16        |

![](./images/Screenshot%202026-05-23%20143743.png)


---

## Step 2: Create Subnets

### Public Subnets

| Subnet          | CIDR        |
| --------------- | ----------- |
| Public-Subnet-1 | 10.0.1.0/24 |
| Public-Subnet-2 | 10.0.2.0/24 |

### Private Subnets

| Subnet           | CIDR        |
| ---------------- | ----------- |
| Private-Subnet-1 | 10.0.3.0/24 |
| Private-Subnet-2 | 10.0.4.0/24 |

![](./images/subnets.png)

---

## Step 3: Configure Internet Gateway

Created an Internet Gateway and attached it to the VPC.

Resource:

* Fintech-IGW

![](./images/internet_gatway.png)

---

## Step 4: Configure Public Route Table

Created Public Route Table.

Route Added:

| Destination | Target           |
| ----------- | ---------------- |
| 0.0.0.0/0   | Internet Gateway |

Associated:

* Public-Subnet-1
* Public-Subnet-2

![](./images/route_table.png)

---

## Step 5: Configure NAT Gateway

Created:

* Elastic IP
* NAT Gateway

Resource:

* Fintech-NAT

Subnet:

* Public-Subnet-1

![](./images/nat-gatway.png)

---

## Step 6: Configure Private Route Table

Created Private Route Table.

Route Added:

| Destination | Target      |
| ----------- | ----------- |
| 0.0.0.0/0   | NAT Gateway |

Associated:

* Private-Subnet-1
* Private-Subnet-2

![](./images/route_table.png)

---

## Step 7: Configure Security Groups

### Bastion Security Group

Inbound Rules:

| Protocol | Port | Source |
| -------- | ---- | ------ |
| SSH      | 22   | My IP  |

Outbound:

* Allow All

![](./images/basion-sg.png)

### Private Application Security Group

Inbound Rules:

| Protocol | Port | Source     |
| -------- | ---- | ---------- |
| SSH      | 22   | Bastion-SG |
| HTTP     | 80   | Bastion-SG |

Outbound:

* Allow All

![](./images/pvt-app-sg.png)

---

## Step 8: Launch Bastion Host

Configuration:

| Parameter     | Value           |
| ------------- | --------------- |
| Instance Name | Bastion-Host    |
| Instance Type | t2.micro        |
| Subnet        | Public-Subnet-1 |
| Public IP     | Enabled         |

![](./images/basion_ec2.png)
---

## Step 9: Launch Private Application Server

Configuration:

| Parameter     | Value              |
| ------------- | ------------------ |
| Instance Name | Private-App-Server |
| Instance Type | t2.micro           |
| Subnet        | Private-Subnet-1   |
| Public IP     | Disabled           |

![](./images/private-ec2.png)

---

## Step 10: Configure Bastion Access

SSH into Bastion Host:

```bash
ssh -i mykey.pem ec2-user@BASTION_PUBLIC_IP
```

Copy PEM key to Bastion:

```bash
scp -i mykey.pem mykey.pem ec2-user@BASTION_PUBLIC_IP:/home/ec2-user/
```

Connect to Private EC2 from Bastion:

```bash
ssh -i mykey.pem ec2-user@PRIVATE_EC2_PRIVATE_IP
```

---

## Step 11: Install Nginx

Installed Nginx on Private EC2:

```bash
sudo dnf update -y
sudo dnf install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

Created Sample Web Page:

```bash
echo "<h1>Secure Private Application Server</h1>" | sudo tee /usr/share/nginx/html/index.html
```

Verification:

```bash
curl localhost
```
![](./images/nginx.png)
---

## Step 12: Create S3 Bucket

Created S3 Bucket:

```text
fintech-private-access-demo
```

Uploaded:

```text
sample.txt
```

---

## Step 13: Create IAM Policy

Created custom policy providing:

* s3:GetObject
* s3:ListBucket

permissions for the project bucket.

![](./images/police-s3read.png)

---

## Step 14: Create IAM Role

Created IAM Role:

```text
PrivateEC2Role
```

Attached:

```text
PrivateEC2-S3ReadOnly Policy
```
![](./images/role_pvtec2.png)
---

## Step 15: Attach IAM Role to EC2

Attached IAM Role to:

```text
Private-App-Server
```

---

## Step 16: Verify IAM Role

Installed AWS CLI:

```bash
sudo dnf install awscli -y
```

Verified role:

```bash
aws sts get-caller-identity
```

Accessed S3 bucket:

```bash
aws s3 ls s3://fintech-private-access-demo
```

Downloaded file:

```bash
aws s3 cp s3://fintech-private-access-demo/sample.txt .
```
![](./images/s3_cli.png)
---

# Security Validation

## Validation 1
Direct SSH access to Private EC2 should fail.
## Validation 2
SSH access to Bastion Host should succeed.
## Validation 3
SSH access from Bastion Host to Private EC2 should succeed.
## Validation 4
IAM Role should successfully access S3 without access keys.

---

# Security Best Practices Implemented

* Private EC2 has no public IP.
* SSH access restricted through Bastion Host.
* Security Groups follow least privilege.
* IAM Role used instead of access keys.
* Password authentication disabled.
* Root login disabled.
* Private subnet uses NAT Gateway for outbound internet access.

---

# Challenges Faced

* Understanding Public and Private Subnets.
* Configuring Route Tables correctly.
* Connecting to Private EC2 through Bastion Host.
* Implementing IAM Roles without access keys.
* Troubleshooting Security Group configurations.

---

# Learning Outcomes

Through this project, I learned:

* AWS VPC architecture design.
* Difference between Public and Private Subnets.
* Internet Gateway and NAT Gateway configuration.
* Bastion Host implementation.
* Security Group configuration and access control.
* IAM Role creation and attachment.
* Secure access to AWS services without credentials.
* Deploying applications in private infrastructure.
* Following AWS security best practices.
* Designing production-ready cloud environments.

---

# Conclusion

This project successfully implemented a secure AWS infrastructure where application servers are isolated within private subnets and accessible only through a Bastion Host. The architecture follows security best practices by eliminating direct internet exposure, enforcing controlled access, and utilizing IAM Roles instead of static credentials. The implementation demonstrates a production-grade approach to network security, access management, and secure resource communication within AWS.
