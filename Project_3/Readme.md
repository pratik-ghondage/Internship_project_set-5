# Centralized Log Aggregation and Monitoring using ELK Stack

## Project Title

**Centralized Log Aggregation and Monitoring using ELK Stack**

---

# Introduction

In modern cloud environments, applications run across multiple servers, making troubleshooting difficult when logs are scattered across different machines. Manually logging into each server to investigate issues consumes significant time and delays incident resolution.

To solve this problem, a centralized logging solution was implemented using the ELK Stack (Elasticsearch, Logstash, and Kibana). This solution collects logs from multiple application servers, processes them centrally, stores them in a searchable format, and provides real-time monitoring dashboards and alerting capabilities.

The implemented architecture enables proactive monitoring, faster troubleshooting, and improved visibility into application behavior.

---

# Objective

The primary objectives of this project are:

* Collect logs from multiple application servers.
* Centralize log storage and analysis.
* Parse and structure Nginx access and error logs.
* Identify and monitor HTTP 4xx and 5xx errors.
* Visualize log metrics through Kibana dashboards.
* Configure alerting mechanisms for abnormal error spikes.
* Improve troubleshooting efficiency and operational visibility.

---

# Technologies Used

| Technology     | Purpose                      |
| -------------- | ---------------------------- |
| AWS EC2        | Infrastructure hosting       |
| Nginx          | Web server generating logs   |
| Filebeat       | Log forwarding agent         |
| Logstash       | Log processing and parsing   |
| Elasticsearch  | Log storage and indexing     |
| Kibana         | Visualization and monitoring |
| Linux (Ubuntu) | Operating System             |

---

# Architecture Diagram

> **Note:** Insert the architecture diagram image here.


![Architecture Diagram](./Images/architecture-diagram.png)


---

# Architecture Explanation

The architecture consists of three major layers:

### 1. Application Layer

Two EC2 instances are configured as application servers.

Each server runs:

* Nginx Web Server
* Filebeat Agent

Nginx generates:

* access.log
* error.log

Filebeat continuously monitors these log files and forwards log entries to Logstash.

---

### 2. Processing Layer

A dedicated ELK EC2 instance hosts:

#### Logstash

Responsibilities:

* Receives logs from Filebeat using Beats protocol.
* Parses Nginx logs.
* Extracts useful fields.
* Categorizes HTTP errors.
* Forwards structured logs to Elasticsearch.

Examples:

* 4xx Client Errors
* 5xx Server Errors

---

### 3. Analytics Layer

#### Elasticsearch

Responsibilities:

* Stores structured logs.
* Creates searchable indexes.
* Provides fast querying capability.

#### Kibana

Responsibilities:

* Dashboard creation.
* Data visualization.
* Error monitoring.
* Alert configuration.

Users access Kibana through a web browser to analyze logs and system behavior.

---

# Implementation Details

## Step 1: Infrastructure Setup

Created the following EC2 instances:

### ELK Server

Purpose:

* Elasticsearch
* Logstash
* Kibana

Instance Configuration:

* Ubuntu Server
* Security Groups configured for:

  * 9200 (Elasticsearch)
  * 5601 (Kibana)
  * 5044 (Logstash Beats Input)

![](./images/ELK_server.png)

---

## Step 2: Elasticsearch Installation

Installed Elasticsearch on ELK Server.

Key configurations:

```yaml
network.host: 0.0.0.0
http.port: 9200
discovery.type: single-node
xpack.security.enabled: false
```

Verification:

```bash
curl http://localhost:9200
```

Successful response confirmed Elasticsearch was operational.

---

## Step 3: Logstash Installation

Installed Logstash.

Created pipeline configuration:

```text
Input:
Filebeat (Port 5044)

Processing:
Parse Nginx Logs

Output:
Elasticsearch
```

Features:

* Log parsing
* Structured field extraction
* Error categorization

---

## Step 4: Kibana Installation

Installed Kibana and configured connection to Elasticsearch.

Configuration:

```yaml
server.host: "0.0.0.0"
elasticsearch.hosts: ["http://localhost:9200"]
```

Kibana provides:

* Dashboards
* Visualizations
* Monitoring
* Alert Management

---

## Step 5: Application Server Setup

Installed Nginx on both application servers.

Verification:

```bash
sudo systemctl status nginx
```

Generated sample web traffic to produce logs.

---

## Step 6: Filebeat Installation

Installed Filebeat on both application servers.

Configured Filebeat to monitor:

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
```

Configured output:

```yaml
output.logstash:
  hosts: ["<ELK_SERVER_IP>:5044"]
```

---
![](./images/Screenshot%202026-05-24%20094610.png)
![](./images/Screenshot%202026-05-24%20094624.png)

## Step 7: Log Flow Verification

Verified the complete flow:

```text
Nginx Logs
      ↓
Filebeat
      ↓
Logstash
      ↓
Elasticsearch
      ↓
Kibana
```

Logs successfully appeared in Kibana.

---

# Dashboard Creation

Created Kibana dashboards for:

### Error Rate Monitoring

Displays:

* 4xx Errors
* 5xx Errors

Purpose:

* Detect application issues quickly.

---

### Requests Per Minute

Displays:

* Incoming request volume

Purpose:

* Traffic monitoring.

---

### Top Client IP Addresses

Displays:

* Most active clients.

Purpose:

* Traffic analysis.
* Security investigations.

---

# Alert Configuration

Configured Kibana alert rules.

Alert Conditions:

* Sudden increase in 4xx errors.
* Sudden increase in 5xx errors.

Notification actions can include:

* Email
* Slack
* Webhook

Purpose:

* Proactive incident detection.

---

# Results

Successfully implemented a centralized logging solution capable of:

* Aggregating logs from multiple servers.
* Parsing and structuring Nginx logs.
* Storing logs in Elasticsearch.
* Visualizing metrics in Kibana.
* Detecting HTTP errors.
* Generating operational insights.

---

# Benefits Achieved

* Faster troubleshooting.
* Centralized visibility.
* Reduced operational effort.
* Real-time monitoring.
* Improved incident response.
* Better log management.

---

# Conclusion

This project demonstrates the implementation of a centralized log aggregation and monitoring platform using the ELK Stack.

Logs from multiple application servers are collected using Filebeat, processed by Logstash, stored in Elasticsearch, and visualized through Kibana dashboards. The solution enables efficient monitoring, quick troubleshooting, and proactive alerting, making it suitable for production-scale environments.

---

# What I Learned

Through this project, I learned:

* ELK Stack architecture and components.
* Elasticsearch installation and configuration.
* Logstash pipeline creation and log parsing.
* Kibana dashboard creation and visualization.
* Filebeat log forwarding configuration.
* Nginx log monitoring.
* Centralized logging concepts.
* Error analysis using structured logs.
* Monitoring and alerting best practices.
* AWS EC2 deployment and troubleshooting.
* Real-world Site Reliability Engineering (SRE) practices.

---

# Future Enhancements

* SSL/TLS encryption between components.
* Multi-node Elasticsearch cluster.
* High availability deployment.
* Log retention policies.
* Integration with CloudWatch and SNS.
* Advanced anomaly detection using Elastic ML.
* Automated incident response workflows.

---
