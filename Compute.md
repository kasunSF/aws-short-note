# 🧠 AWS Compute Services Comparison

| Service | When to Use | Pros | Cons | Mgmt Overhead | Cost Model / Estimate |
|--------|------------|------|------|---------------|----------------------|
| **AWS App Runner** | Simple web apps / APIs from container or code (no infra thinking) | Fully managed, auto scaling, HTTPS + LB included, fast setup | Limited customization, not for complex architectures | 🟢 Very Low | Pay per vCPU + memory + requests (mid-range cost) |
| **AWS Batch** | Large-scale batch jobs (ETL, ML training, simulations) | Auto provisioning, job queueing, supports Spot for cheap compute | Not for real-time apps, setup complexity | 🟡 Medium | Pay for underlying EC2/Fargate (can be very cheap with Spot) |
| **Amazon EC2** | Full control workloads, legacy apps, custom infra | Maximum flexibility, any OS/runtime, cheapest at scale | You manage everything (patching, scaling, HA) | 🔴 High | Pay per instance (On-demand / Reserved / Spot) |
| **EC2 Image Builder** | Standardizing AMIs for security/compliance | Automates image creation, reduces drift | Not a runtime compute service | 🟡 Medium | Small cost (build infra + storage) |
| **Elastic Beanstalk** | Traditional web apps (quick deploy but some control needed) | PaaS: handles scaling, LB, deployment | Less flexible than EC2, more opaque | 🟡 Medium | No extra cost (pay for EC2, LB, etc.) |
| **AWS Global View** | Multi-region visibility of EC2/VPC resources | Centralized dashboard | Not compute, just visibility | 🟢 Very Low | Free |
| **AWS Lambda** | Event-driven, short-lived workloads (APIs, automation) | No servers, auto-scale to zero, very cheap at low usage | Cold starts, max execution time (~15 min), stateless | 🟢 Very Low | Pay per request + execution time |
| **Amazon Lightsail** | Simple VPS (WordPress, small apps, beginners) | Easy, predictable pricing, bundled services | Limited scalability, less AWS integration | 🟢 Low | Fixed monthly pricing |
| **AWS Outposts** | Hybrid cloud (on-prem + AWS) | Same AWS APIs on-prem, low latency | Expensive, hardware commitment | 🔴 High | Very high (hardware + service fees) |
| **AWS Parallel Computing Service (AWS ParallelCluster)** | HPC workloads (scientific computing, simulations) | Scales to thousands of nodes, HPC optimized | Complex setup, niche use case | 🔴 High | Pay for EC2 (often Spot for savings) |
| **Serverless Application Repository** | Reuse/share serverless apps (Lambda-based) | Fast deployment of prebuilt apps | Not compute itself | 🟢 Very Low | Free (pay for underlying services) |

---

# 🧩 Key Insights

## 1. Control vs Convenience Spectrum


Most Control -------------------------------------> Least Control

EC2 → Beanstalk → App Runner → Lambda


- **EC2** = full control, full responsibility  
- **Lambda** = no control, no responsibility  

---

## 2. Cost Efficiency Pattern

| Scenario | Cheapest Option |
|---------|----------------|
| Spiky / unpredictable traffic | **Lambda** |
| Always-on workloads | **EC2 Reserved / Savings Plans** |
| Batch workloads | **AWS Batch + Spot** |
| Small simple apps | **Lightsail** |

---

## 3. Typical Real-World Architecture

Most production systems **combine multiple services**:

- API → **Lambda / App Runner**
- Background jobs → **Batch**
- Legacy system → **EC2**
- Hybrid → **Outposts**

---

## 4. Simple Decision Tree

- Need **full OS control?** → EC2  
- Need **simple web app deployment?** → App Runner / Beanstalk  
- Need **event-driven / serverless?** → Lambda  
- Need **batch processing?** → Batch  
- Need **cheap VPS?** → Lightsail  
- Need **on-prem AWS?** → Outposts  

---

# 💡 Practical Rule of Thumb

- Start with **Lambda** (if possible)  
- Move to **App Runner / Beanstalk** if app grows  
- Use **EC2** only when you *must*  