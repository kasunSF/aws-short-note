# 🧠 AWS Management & Governance — Usage Guide with Examples

This section explains **what each service is used for**, **when to use it**, and **real-world examples** (very useful for interviews + architecture design).

---

## ⚙️ Core Monitoring, Logging & Observability

### **CloudWatch**
- **What**: Metrics, logs, alarms, dashboards
- **When to use**: Always — default monitoring layer
- **Use cases**:
  - Monitor EC2 CPU → auto-scale when >70%
  - Alert when Lambda errors spike
  - Centralized application logs

---

### **CloudTrail**
- **What**: Tracks API calls and user activity
- **When to use**: Security, auditing, compliance
- **Use cases**:
  - Who deleted an S3 bucket?
  - Detect unauthorized IAM activity
  - Compliance auditing (SOC2, ISO)

---

### **Amazon Prometheus (AMP)**
- **What**: Metrics monitoring for Kubernetes (Prometheus-compatible)
- **When to use**: EKS / container workloads
- **Use cases**:
  - Monitor microservices latency in Kubernetes
  - Capture custom app metrics

---

### **Amazon Managed Grafana**
- **What**: Visualization dashboards
- **When to use**: Advanced dashboards across multiple data sources
- **Use cases**:
  - Combine CloudWatch + Prometheus metrics
  - Real-time system dashboards

---

## 📈 Scaling & Optimization

### **AWS Auto Scaling**
- **What**: Automatically scale resources
- **When to use**: Variable traffic workloads
- **Use cases**:
  - Scale EC2 fleet during peak hours
  - Scale DynamoDB throughput

---

### **AWS Compute Optimizer**
- **What**: Recommends better instance sizes
- **When to use**: Cost optimization
- **Use cases**:
  - Detect over-provisioned EC2 instances
  - Suggest smaller instance types

---

### **Trusted Advisor**
- **What**: Best practice recommendations (cost, security, performance)
- **When to use**: Ongoing optimization reviews
- **Use cases**:
  - Identify unused EBS volumes
  - Detect open security groups

---

## 🏗️ Infrastructure as Code & Deployment

### **CloudFormation**
- **What**: Infrastructure as Code (IaC)
- **When to use**: Repeatable deployments
- **Use cases**:
  - Deploy full stack (VPC + EC2 + RDS)
  - Version-controlled infrastructure

---

### **AWS Service Catalog**
- **What**: Curated IaC templates for teams
- **When to use**: Governance in large orgs
- **Use cases**:
  - Developers launch approved architectures only
  - Standardized environments

---

### **AWS Proton**
- **What**: Platform engineering (infra templates for devs)
- **When to use**: Microservices at scale
- **Use cases**:
  - Developers deploy services without infra knowledge
  - Standardized CI/CD pipelines

---

### **Launch Wizard**
- **What**: Guided deployment for complex apps
- **When to use**: Enterprise apps (SAP, SQL Server)
- **Use cases**:
  - Deploy SAP HANA with best practices
  - Set up Microsoft SQL clusters

---

## 🏢 Multi-Account Governance

### **AWS Organizations**
- **What**: Manage multiple AWS accounts
- **When to use**: Any multi-account setup
- **Use cases**:
  - Separate dev / prod accounts
  - Central billing

---

### **AWS Control Tower**
- **What**: Automated multi-account setup with guardrails
- **When to use**: Enterprise landing zone
- **Use cases**:
  - Enforce security policies across accounts
  - Set up compliant AWS environment quickly

---

### **Service Quotas**
- **What**: Manage AWS limits
- **When to use**: Scaling planning
- **Use cases**:
  - Increase EC2 instance limits
  - Track service limits usage

---

## 🔐 Security, Compliance & Auditing

### **AWS Config**
- **What**: Tracks resource configurations + compliance
- **When to use**: Compliance monitoring
- **Use cases**:
  - Ensure S3 buckets are not public
  - Track security group changes

---

### **AWS License Manager**
- **What**: Manage software licenses
- **When to use**: Enterprise licensing control
- **Use cases**:
  - Track Oracle/Windows licenses
  - Prevent license overuse

---

### **AWS Health Dashboard**
- **What**: AWS service health status
- **When to use**: Incident awareness
- **Use cases**:
  - Identify AWS outages affecting your apps
  - Regional service issues

---

### **AWS Resilience Hub**
- **What**: Analyze app resilience
- **When to use**: DR planning
- **Use cases**:
  - Validate failover readiness
  - Improve recovery strategies

---

### **AWS Well-Architected Tool**
- **What**: Evaluate architecture best practices
- **When to use**: Architecture reviews
- **Use cases**:
  - Identify security gaps
  - Improve cost/performance

---

## 🔄 Operations & Automation

### **AWS Systems Manager**
- **What**: Central operations hub
- **When to use**: Manage EC2 & hybrid infra
- **Use cases**:
  - Patch EC2 instances
  - Run remote commands
  - Store secrets (Parameter Store)

---

### **Incident Manager**
- **What**: Incident response automation
- **When to use**: Production systems
- **Use cases**:
  - Auto-create incident tickets
  - Notify on-call engineers

---

### **AWS User Notifications**
- **What**: Central notifications system
- **When to use**: Alert consolidation
- **Use cases**:
  - Receive billing alerts
  - Service updates

---

### **Amazon Q Developer (AWS Chatbot)**
- **What**: ChatOps + AI assistant
- **When to use**: Slack/Teams integration
- **Use cases**:
  - Get alerts in Slack
  - Run AWS commands via chat

---

## 🔍 Resource Discovery & Organization

### **AWS Resource Explorer**
- **What**: Search AWS resources
- **When to use**: Large environments
- **Use cases**:
  - Find all EC2 instances across regions
  - Locate unused resources

---

### **Resource Groups & Tag Editor**
- **What**: Group resources by tags
- **When to use**: Cost allocation, organization
- **Use cases**:
  - Group by project/team
  - Bulk update tags

---

## 🌍 Specialized / Industry Services

### **AWS for SAP**
- **What**: SAP-specific tooling
- **When to use**: SAP workloads
- **Use cases**:
  - Manage SAP HANA environments
  - Optimize SAP performance

---

### **AWS Telco Network Builder**
- **What**: Telecom network deployment
- **When to use**: Telco workloads
- **Use cases**:
  - Deploy 5G networks
  - Manage telecom infrastructure

---

### **AWS Partner Central**
- **What**: Partner management platform
- **When to use**: AWS partners only
- **Use cases**:
  - Manage marketplace listings
  - Track sales opportunities

---

### **AWS Sustainability**
- **What**: Track environmental impact
- **When to use**: ESG reporting
- **Use cases**:
  - Measure carbon footprint
  - Optimize sustainability goals

---

# 🧩 Key Mental Model (Very Important)

## Governance Stack
Organizations → Control Tower → Config → CloudTrail → Trusted Advisor

- **Organizations** = account structure  
- **Control Tower** = guardrails  
- **Config** = compliance  
- **CloudTrail** = auditing  
- **Trusted Advisor** = optimization  

---

# 💡 Practical Rule of Thumb

- Always enable **CloudWatch + CloudTrail + Config**
- Use **Organizations + Control Tower** for multi-account setups
- Use **Systems Manager** as your ops backbone
- Use **Trusted Advisor + Compute Optimizer** for cost control
- Use **Well-Architected Tool** regularly for improvements