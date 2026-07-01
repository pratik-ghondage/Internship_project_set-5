# Production-Ready Blue-Green Deployment using Jenkins and Application Load Balancer

## Introduction

Modern software applications require frequent updates and feature releases. Traditional deployment methods often involve directly updating production servers, which can result in downtime, service interruptions, and deployment risks.

To overcome these challenges, organizations adopt the **Blue-Green Deployment Strategy**, which provides a zero-downtime deployment mechanism by maintaining two identical production environments. One environment serves live traffic while the other receives new deployments and validation before traffic is switched.

This project demonstrates the implementation of a production-style Blue-Green Deployment pipeline using AWS EC2, Application Load Balancer (ALB), Jenkins, and GitHub.

---

# Objective

The primary objectives of this project are:

* Implement a Blue-Green deployment strategy.
* Achieve zero-downtime deployments.
* Automate application deployment using Jenkins.
* Route production traffic using an Application Load Balancer.
* Perform health checks before releasing a new version.
* Automatically switch traffic to the updated environment.
* Enable rollback capability in case of deployment failure.

---

# Technologies Used

| Technology                | Purpose                             |
| ------------------------- | ----------------------------------- |
| AWS EC2                   | Hosting Blue and Green environments |
| Application Load Balancer | Traffic routing                     |
| Jenkins                   | CI/CD Automation                    |
| GitHub                    | Source Code Management              |
| Nginx                     | Web Server                          |
| AWS CLI                   | Load Balancer Traffic Switching     |
| SSH/SCP                   | Remote Deployment                   |

---

# Architecture Diagram



![Architecture Diagram](./Images/Architecture-diagram.png)


---

# Architecture Explanation

The architecture consists of two separate application environments:

### Blue Environment

* Hosted on an EC2 instance.
* Serves production traffic initially.
* Registered with Blue Target Group.

### Green Environment

* Hosted on another EC2 instance.
* Receives new application deployments.
* Registered with Green Target Group.

### Application Load Balancer (ALB)

* Receives user traffic.
* Routes requests to the active target group.
* Switches traffic between Blue and Green environments.

### Jenkins Server

* Pulls source code from GitHub.
* Detects the currently active environment.
* Deploys the application to the inactive environment.
* Performs health validation.
* Switches ALB traffic upon successful validation.
* Initiates rollback when deployment fails.

### GitHub Repository

* Stores application code.
* Stores Jenkinsfile and deployment scripts.
* Acts as the source of truth for CI/CD operations.

---

# Implementation Flow

## Step 1: Infrastructure Setup

Two EC2 instances were launched:

| Environment | Instance     |
| ----------- | ------------ |
| Blue        | Blue-Server  |
| Green       | Green-Server |

Nginx was installed on both instances.

```bash
sudo apt update
sudo apt install nginx -y
```

Different application versions were deployed to each environment for testing.
![](./images/green-nginx.png)
![](./images/blue-nginx.png)

---

## Step 2: Target Group Creation

Two Target Groups were created:

### Blue Target Group

* Protocol: HTTP
* Port: 80
* Registered Blue Server

### Green Target Group

* Protocol: HTTP
* Port: 80
* Registered Green Server

Health Check Configuration:

```text
Path: /
Port: 80
Protocol: HTTP
```
![](./images/tg.png)

---

## Step 3: Application Load Balancer Setup

An Application Load Balancer was created.

Configuration:

* Internet Facing
* HTTP Listener (Port 80)
* Associated with both target groups

Initially:

```text
ALB → Blue Target Group
```

All user traffic was directed to the Blue environment.

![](./images/blue-green-alb.png)

---

## Step 4: Jenkins Setup

A dedicated Jenkins EC2 instance was launched.

Installed components:

```bash
Java
Jenkins
Git
AWS CLI
```
![](./images/jenkins-installation.png)

Jenkins was configured with:

* GitHub repository integration
* Pipeline support
* AWS permissions using IAM Role

![](./images/pipeline-config.png)

---

## Step 5: GitHub Repository Configuration

Repository Structure:

```text
blue-green-demo/
│
├── Jenkinsfile
├── deploy.sh
└── index.html
```

The repository stores:

* Application code
* Deployment script
* Jenkins Pipeline configuration

![](./images/github-repo.png)

---

## Step 6: Deployment Script

The deployment script performs:

1. Detect deployment target.
2. Copy application files.
3. Update web server content.
4. Restart Nginx.

Example deployment flow:

```text
Deploy to Green
→ Copy index.html
→ Restart Nginx
→ Verify deployment
```
![](./images/version1-blue.png)
![](./images/Screenshot%202026-05-23%20200245.png)
---

## Step 7: Jenkins Pipeline

Pipeline Stages:

### Clone Repository

Fetch latest code from GitHub.

### Detect Active Environment

Determine whether Blue or Green is currently serving production traffic.

### Deploy

Deploy updated application to inactive environment.

### Health Check

Validate application availability.

### Switch Traffic

Update ALB listener to point to the new target group.

### Rollback

Revert traffic if deployment fails.

![](./images/build-sucess.png)
![](./images/alb-blue-tg.png)

---

# Blue-Green Deployment Workflow

## Initial State

```text
Users
  ↓
ALB
  ↓
Blue Target Group
  ↓
Blue Server
```

Blue environment serves production traffic.

---

## Deployment Process

```text
Developer Pushes Code
        ↓
GitHub Repository
        ↓
Jenkins Pipeline
        ↓
Deploy to Green Environment
        ↓
Health Check
        ↓
Switch ALB Traffic
        ↓
Users Access New Version
```

---

## After Successful Deployment

```text
Users
  ↓
ALB
  ↓
Green Target Group
  ↓
Green Server
```

Production traffic is now served by Green environment.

---

# Rollback Mechanism

If deployment validation fails:

```text
Health Check Failed
        ↓
Rollback Triggered
        ↓
ALB Reverted
        ↓
Blue Environment Restored
```

This prevents users from accessing a faulty application version.

---

# Testing Performed

### Test 1: Environment Validation

Verified:

* Blue Server accessible.
* Green Server accessible.

### Test 2: ALB Routing

Confirmed traffic routing through ALB.

### Test 3: Blue to Green Deployment

Verified:

* Deployment successful.
* Traffic switched automatically.

### Test 4: Green to Blue Deployment

Verified:

* Reverse deployment successful.
* Traffic switched correctly.

### Test 5: Rollback Validation

Simulated failure and verified rollback logic.

---

# Project Outcomes

The project successfully demonstrated:

* Automated CI/CD Pipeline
* Blue-Green Deployment Strategy
* Application Load Balancer Traffic Switching
* Zero Downtime Deployment
* Automated Health Validation
* Rollback Capability
* Infrastructure Automation

---

# Challenges Faced

* Jenkins executor availability issues.
* Node offline due to low temporary storage.
* GitHub authentication using Personal Access Token.
* ALB target group switching validation.
* Jenkins Pipeline debugging.

---

# Learning Outcomes

Through this project, I learned:

* Blue-Green deployment architecture.
* Application Load Balancer configuration.
* AWS Target Group management.
* Jenkins Pipeline creation and troubleshooting.
* GitHub integration with Jenkins.
* Automated deployment using shell scripting.
* Health-check-driven deployment strategies.
* Production deployment best practices.
* Rollback implementation techniques.
* CI/CD concepts used in real-world DevOps environments.

---

# Conclusion

This project successfully implemented a Production-Ready Blue-Green Deployment solution using AWS and Jenkins. By maintaining separate Blue and Green environments, the deployment process achieved zero downtime while ensuring application reliability. The integration of Jenkins automation, health checks, ALB traffic switching, and rollback functionality demonstrates a practical DevOps deployment model commonly used in production systems.

The project enhanced understanding of CI/CD pipelines, deployment automation, infrastructure management, and modern software delivery practices.
