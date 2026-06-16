# Infrastructure Drift Detection and Automated Remediation using Terraform and AWS Lambda

## Project Title

**Infrastructure Drift Detection and Automated Remediation using Terraform and AWS Lambda**

---

# 1. Introduction

Infrastructure as Code (IaC) is widely adopted in cloud environments to ensure consistent and repeatable infrastructure deployments. Terraform is one of the most popular IaC tools used to provision and manage cloud resources.

However, infrastructure drift occurs when resources managed by Terraform are manually modified outside of Terraform, such as through the AWS Management Console. These unauthorized changes can lead to security vulnerabilities, configuration inconsistencies, compliance violations, and operational issues.

This project demonstrates an automated solution that detects infrastructure drift and restores resources to their approved state using AWS services and Terraform.

---

# 2. Objective

The primary objectives of this project are:

* Provision cloud infrastructure using Terraform.
* Simulate infrastructure drift by manually modifying resources.
* Detect configuration changes using AWS Config.
* Automatically remediate unauthorized changes using AWS Lambda.
* Maintain infrastructure consistency and compliance.
* Log remediation activities using Amazon CloudWatch.

---

# 3. Technologies Used

| Technology         | Purpose                                          |
| ------------------ | ------------------------------------------------ |
| Terraform          | Infrastructure provisioning                      |
| AWS EC2            | Compute resource                                 |
| AWS Security Group | Network access control                           |
| Amazon S3          | Storage resource and AWS Config delivery channel |
| AWS Config         | Configuration monitoring and drift detection     |
| Amazon EventBridge | Event routing                                    |
| AWS Lambda         | Automated remediation                            |
| Amazon CloudWatch  | Logging and monitoring                           |

---

# 4. Architecture Overview

## Architecture Diagram


![Architecture Diagram](./Images/architecture-diagram.png)


---

## Architecture Explanation

The solution consists of the following components:

### Terraform

Terraform provisions and manages the desired infrastructure state, including:

* EC2 Instance
* Security Group
* S3 Bucket
* Lambda Function
* IAM Role
* EventBridge Rule

### AWS Config

AWS Config continuously monitors resource configurations and records changes made to AWS resources.

### EventBridge

AWS Config sends configuration change events to Amazon EventBridge whenever a monitored resource is modified.

### AWS Lambda

EventBridge triggers a Lambda function that automatically restores the affected resources to their approved configuration.

### CloudWatch Logs

Lambda execution logs are stored in CloudWatch for auditing and troubleshooting purposes.

---

# 5. Project Workflow

## Step 1: Infrastructure Provisioning

Terraform provisions the following resources:

* EC2 Instance
* Security Group
* S3 Bucket

Example resources:

* EC2 Instance: Terraform-Managed-Server
![](./images/ec2-instance.png)
* Security Group: drift-detection-sg
![](./images/ec2-sg.png)
* S3 Bucket: Drift Detection Storage
![](./images/bucket.png)
---

## Step 2: Simulating Infrastructure Drift

Manual changes were intentionally introduced to create drift.

### Security Group Drift

Added an unauthorized inbound rule:

* HTTP (Port 80)
* Source: 0.0.0.0/0

### EC2 Tag Drift

Modified:

```text
Environment = Production
```
![](./images/tsg-production.png)

to:

```text
Environment = xxxxxx
```
![](./images/tag-teraform-maged.png)

These changes created a mismatch between the Terraform state and the actual infrastructure.

---

## Step 3: Drift Detection

AWS Config was enabled to monitor resource configuration changes.

AWS Config performs:

* Resource inventory tracking
* Configuration change monitoring
* Configuration history recording

When drift occurs:

1. AWS Config detects the change.
2. A configuration event is generated.
3. The event is forwarded to EventBridge.

![](./images/aws-config.png)

---

## Step 4: Automated Remediation

AWS Lambda performs remediation actions.

The Lambda function:

### Restores EC2 Tags

Changes:

```text
Environment = xxxxxx
```

Back to:

```text
Environment = Production
```

### Removes Unauthorized Security Group Rule

Removes:

```text
Port 80
Source: 0.0.0.0/0
```

Thus returning the infrastructure to the approved state.

---

## Step 5: Logging and Monitoring

Amazon CloudWatch Logs captures:

* Lambda execution details
* Drift detection events
* Remediation activities
* Errors and exceptions

Example log output:

```text
Drift detected. Starting remediation...
EC2 tag restored
Unauthorized SG rule removed
```
![](./images/cloud-watch-logs.png)
![](./images/cloud-watch-logs2.png)
---

# 6. Terraform Implementation

## Provider Configuration

Configured AWS provider:

```hcl
provider "aws" {
  region = "ap-south-1"
}
```

---

## Resources Created

### EC2 Instance

Terraform provisions a Linux EC2 instance.

### Security Group

Configured to allow:

* SSH (Port 22)

### S3 Bucket

Used for:

* Infrastructure storage
* AWS Config delivery channel

![](./images/bucket.png)

### IAM Role

Provides permissions to:

* AWS Lambda
* CloudWatch Logs
* EC2 operations


### Lambda Function

Uploads and deploys:

```text
lambda.zip
```

containing remediation logic.
![](./images/lambda.png)

### EventBridge Rule

Triggers Lambda when AWS Config detects configuration changes.
![](./images/Eventbridge.png)

---

# 7. Lambda Remediation Logic

The Lambda function performs the following tasks:

### Restore EC2 Tags

Uses:

```python
create_tags()
```

to restore approved tags.

### Remove Unauthorized Security Group Rules

Uses:

```python
revoke_security_group_ingress()
```

to remove unauthorized inbound rules.

### Logging

Uses:

```python
print()
```

statements to record remediation actions in CloudWatch.

![](./images/lambda.png)

---

# 8. Testing and Validation

## Test Case 1: Security Group Drift

### Action

Added:

```text
HTTP Port 80
Source: Anywhere
```

### Expected Result

Lambda removes the rule automatically.

### Result

Passed Successfully.

---

## Test Case 2: EC2 Tag Drift

### Action

Changed:

```text
Environment = Production
```

to:

```text
Environment = xxxxxxx
```

### Expected Result

Lambda restores the original tag.

### Result

Passed Successfully.

---

# 9. Evidence Collected

The following screenshots were collected during implementation:

1. Terraform Apply Output
2. EC2 Instance Creation
3. Security Group Creation
4. S3 Bucket Creation
5. Manual Drift Simulation
6. AWS Config Configuration
7. Lambda Function Deployment
8. CloudWatch Logs
9. Remediation Success Verification

---

# 10. Benefits of the Solution

* Prevents unauthorized infrastructure changes.
* Maintains Terraform compliance.
* Improves security posture.
* Enables automated governance.
* Reduces operational effort.
* Provides audit logs for compliance requirements.

---

# 11. Challenges Faced

During implementation, the following challenges were encountered:

* AWS Config setup and resource recording.
* Lambda IAM permission configuration.
* Event-driven remediation workflow design.
* Terraform resource dependency management.
* CloudWatch log verification.

These challenges helped improve understanding of AWS automation services.

---

# 12. Conclusion

This project successfully demonstrated Infrastructure Drift Detection and Automated Remediation using Terraform and AWS services.

Infrastructure was provisioned using Terraform, drift was intentionally introduced through manual changes, AWS Config detected the changes, and AWS Lambda automatically restored the infrastructure to its approved state. CloudWatch logs provided visibility into all remediation activities.

The solution effectively ensures configuration consistency, reduces manual intervention, and improves cloud governance.

---

# 13. What I Learned

Through this project, I learned:

* Infrastructure as Code using Terraform.
* AWS Config configuration monitoring.
* Infrastructure drift concepts and detection mechanisms.
* AWS Lambda serverless automation.
* Event-driven architecture using EventBridge.
* IAM role and permission management.
* CloudWatch logging and monitoring.
* Automated infrastructure remediation techniques.
* Cloud governance and compliance best practices.
* Real-world DevOps automation workflows.

This project provided practical experience in implementing automated cloud operations and infrastructure compliance solutions.
