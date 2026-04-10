# 🌐 AWS Networking & Content Delivery — Key Use Cases & Highlights

This is a **practical, real-world guide** to when and why you use each service, plus examples (great for interviews + system design).

---

## 🌍 Core Networking Foundation

### **Amazon VPC**
- **What**: Your private network in AWS (subnets, routing, security)
- **Key highlights**:
  - Full control over IP ranges, routing, security (NACLs, SGs)
  - Public + private subnet design
- **When to use**: Always (every AWS workload runs inside a VPC)
- **Example**:
  - Web app:  
    - Public subnet → ALB  
    - Private subnet → EC2 / RDS  

---

## 🌐 DNS & Traffic Routing

### **Amazon Route 53**
- **What**: DNS + domain registration
- **Key highlights**:
  - Health checks + failover routing
  - Latency-based and geo routing
- **When to use**: Any internet-facing application
- **Example**:
  - Route users to nearest region (Sydney vs Singapore)
  - Failover to backup region if primary fails

---

### **Route 53 Global Resolver**
- **What**: Hybrid DNS resolver (on-prem ↔ AWS)
- **Key highlights**:
  - Enables DNS queries between on-prem and VPC
  - Supports hybrid architectures
- **When to use**: Hybrid cloud setups
- **Example**:
  - On-prem system resolving AWS private domain names

---

## 🚀 Content Delivery & Performance

### **CloudFront**
- **What**: CDN (Content Delivery Network)
- **Key highlights**:
  - Global edge locations
  - Caches static + dynamic content
  - DDoS protection (Shield)
- **When to use**: Improve latency globally
- **Example**:
  - Serve website images/videos globally
  - Cache API responses for faster delivery

---

### **Global Accelerator**
- **What**: Improves global app performance via AWS network
- **Key highlights**:
  - Static IPs
  - Routes traffic via AWS backbone (not internet)
- **When to use**: Real-time or latency-sensitive apps
- **Example**:
  - Gaming app with global users
  - Financial trading platform

---

## 🔌 Connectivity (Hybrid & High Performance)

### **Direct Connect**
- **What**: Dedicated private connection to AWS
- **Key highlights**:
  - Low latency, consistent performance
  - Bypasses public internet
- **When to use**: Enterprise / hybrid workloads
- **Example**:
  - Bank connecting on-prem data center to AWS
  - Large data transfer (TBs daily)

---

### **AWS Data Transfer Terminal**
- **What**: Physical location for high-speed data upload
- **Key highlights**:
  - Very high throughput (offline transfer)
- **When to use**: Massive data migration
- **Example**:
  - Upload petabytes of data into S3

---

### **RTB Fabric**
- **What**: Ultra-low latency private connectivity (ad-tech)
- **Key highlights**:
  - Designed for real-time bidding systems
- **When to use**: Ad-tech / real-time bidding platforms
- **Example**:
  - Programmatic advertising auctions in milliseconds

---

## 🔗 API & Application Networking

### **API Gateway**
- **What**: Managed API front door
- **Key highlights**:
  - Authentication, throttling, caching
  - Supports REST, HTTP, WebSocket APIs
- **When to use**: Serverless or microservices APIs
- **Example**:
  - Frontend → API Gateway → Lambda backend
  - Rate limiting public APIs

---

### **AWS App Mesh**
- **What**: Service mesh for microservices
- **Key highlights**:
  - Traffic control (routing, retries)
  - Observability (metrics, tracing)
- **When to use**: Complex microservices architectures
- **Example**:
  - Control traffic between services in EKS
  - Canary deployments (10% → new version)

---

### **AWS Cloud Map**
- **What**: Service discovery
- **Key highlights**:
  - Dynamic service registry
  - Works with ECS/EKS
- **When to use**: Microservices discovery
- **Example**:
  - Service A finds Service B dynamically
  - No hardcoded IPs

---

## 🔄 High Availability & Disaster Recovery

### **Application Recovery Controller (ARC)**
- **What**: Failover control + readiness checks
- **Key highlights**:
  - Central failover management
  - Readiness validation before disaster
- **When to use**: Mission-critical apps
- **Example**:
  - Switch traffic from primary to backup region
  - Ensure DR environment is ready

---

# 🧩 Key Architecture Patterns

## 1. Typical Web Architecture


User → Route 53 → CloudFront → API Gateway → Lambda / EC2 (in VPC)


---

## 2. Hybrid Architecture


On-Prem → Direct Connect → VPC → Private Services


---

## 3. Microservices Architecture


Services → App Mesh + Cloud Map → API Gateway


---

# ⚖️ Quick Decision Guide

| Need | Service |
|------|--------|
| DNS routing | Route 53 |
| Global CDN | CloudFront |
| API management | API Gateway |
| Private network | VPC |
| Hybrid connectivity | Direct Connect |
| Microservices control | App Mesh |
| Service discovery | Cloud Map |
| Ultra-low latency global routing | Global Accelerator |
| Disaster recovery orchestration | ARC |

---

# 💡 Practical Rule of Thumb

- Always start with **VPC + Route 53**
- Add **CloudFront** for global performance
- Use **API Gateway** for APIs (especially serverless)
- Use **Direct Connect** for enterprise hybrid setups
- Use **App Mesh + Cloud Map** only when microservices become complex