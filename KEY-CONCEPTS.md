# 🧠 AWS Key Concepts Uncovered from Questions

---

## 📦 S3 & Data Transfer

### 🔹 **S3 Transfer Acceleration**
- **Use when**:  
  - Global uploads → single bucket  
  - High-speed internet available  
- **Key insight**: Uses CloudFront edge network  
- **Trigger words**:  
  - “global upload”, “fastest transfer”, “minimize latency”  
- **Example**:  
  - IoT data from multiple continents → one S3 bucket  

---

### 🔹 **S3 + Athena**
- **Use when**:  
  - Query data directly in S3  
  - Ad-hoc / infrequent queries  
- **Key insight**:  
  - No ETL needed  
  - Serverless SQL  
- **Trigger words**:  
  - “JSON logs in S3”, “simple queries”, “low overhead”  

---

### 🔹 **S3 Intelligent-Tiering**
- **Use when**:  
  - Unknown / unpredictable access pattern  
- **Key insight**:  
  - Automatically moves between tiers  
- **Trigger words**:  
  - “frequent + infrequent”, “unpredictable access”  

---

### 🔹 **S3 Lifecycle → Glacier**
- **Use when**:  
  - Data becomes cold after X days  
- **Key insight**:  
  - Cheapest long-term storage  
- **Trigger words**:  
  - “after 30 days no access”, “archive”, “retain long-term”  

---

## 🌐 Networking

### 🔹 **VPC Endpoint (S3 Gateway Endpoint)**
- **Use when**:  
  - Access S3 without internet/NAT  
- **Key insight**:  
  - Private AWS backbone access  
- **Trigger words**:  
  - “no internet”, “private access to S3”  

---

### 🔹 **CloudFront (CDN)**
- **Use when**:  
  - Global users → reduce latency  
- **Key insight**:  
  - Caches static + dynamic (via origins)  
- **Trigger words**:  
  - “global users”, “reduce latency”  

---

### 🔹 **Global Accelerator**
- **Use when**:  
  - Real-time apps (UDP, gaming, VoIP)  
- **Key insight**:  
  - Uses AWS backbone instead of internet  
- **Trigger words**:  
  - “lowest latency routing”, “multi-region failover”  

---

## 💾 Storage

### 🔹 **EFS**
- **Use when**:  
  - Shared file system across EC2  
- **Key insight**:  
  - Multi-AZ shared storage  
- **Trigger words**:  
  - “multiple EC2 instances need same files”  

---

### 🔹 **Snowball Edge**
- **Use when**:  
  - Large data migration (TB–PB)  
  - Limited bandwidth  
- **Key insight**:  
  - Offline transfer = fastest  
- **Trigger words**:  
  - “70TB”, “low bandwidth”, “fast migration”  

---

### 🔹 **S3 File Gateway**
- **Use when**:  
  - Hybrid storage (on-prem → S3)  
- **Key insight**:  
  - Presents S3 as NFS/SMB  
- **Trigger words**:  
  - “on-prem file server”, “extend storage”  

---

## 🔄 Messaging & Integration

### 🔹 **SNS + SQS Fan-out**
- **Use when**:  
  - Multiple consumers need same message  
- **Key insight**:  
  - SNS = broadcast  
  - SQS = buffering  
- **Trigger words**:  
  - “multiple consumers”, “decouple”  

---

### 🔹 **SQS (Queue-based scaling)**
- **Use when**:  
  - Decouple + scale workers  
- **Key insight**:  
  - Scale based on queue depth  
- **Trigger words**:  
  - “variable workload”, “job queue”  

---

### 🔹 **SQS FIFO**
- **Use when**:  
  - Order must be preserved  
- **Key insight**:  
  - Exactly-once + ordered processing  
- **Trigger words**:  
  - “process in order”  

---

## 🔐 Security

### 🔹 **Secrets Manager**
- **Use when**:  
  - Credentials management  
- **Key insight**:  
  - Auto rotation  
- **Trigger words**:  
  - “rotate credentials”, “reduce overhead”  

---

### 🔹 **IAM Role (for EC2)**
- **Use when**:  
  - EC2 needs AWS access  
- **Key insight**:  
  - No hardcoded credentials  
- **Trigger words**:  
  - “EC2 access S3 securely”  

---

### 🔹 **AWS Config**
- **Use when**:  
  - Track configuration changes  
- **Key insight**:  
  - Compliance + auditing  
- **Trigger words**:  
  - “detect config changes”  

---

### 🔹 **CloudTrail**
- **Use when**:  
  - Track API calls  
- **Key insight**:  
  - Who did what  
- **Trigger words**:  
  - “audit API activity”  

---

### 🔹 **AWS Shield Advanced**
- **Use when**:  
  - DDoS protection (critical apps)  
- **Key insight**:  
  - Advanced protection for ELB, CloudFront  
- **Trigger words**:  
  - “large-scale DDoS”  

---

## 🧮 Compute & Scaling

### 🔹 **Lambda + SQS (Decoupling)**
- **Use when**:  
  - High throughput ingestion  
- **Key insight**:  
  - Prevent throttling  

---

### 🔹 **Auto Scaling based on SQS**
- **Use when**:  
  - Queue-driven workloads  
- **Key insight**:  
  - Scale on demand  

---

### 🔹 **Aurora + Read Replicas**
- **Use when**:  
  - Heavy read workloads  
- **Key insight**:  
  - Auto scaling read replicas  

---

## 🧠 Architecture Patterns (Hidden Gold)

### 🔥 1. Serverless Pattern

S3 + CloudFront + API Gateway + Lambda + DynamoDB

- Ultra scalable  
- Minimal ops  

---

### 🔥 2. Event-driven Processing

S3 → SQS → Lambda → S3

- Decoupled  
- Durable  

---

### 🔥 3. Streaming Pattern

Kinesis → Lambda → DynamoDB

- Real-time processing  

---

## 🎯 Exam Patterns (VERY IMPORTANT)

### 🧩 Always choose:
- Serverless over managed over EC2  
- Managed service over custom solution  
- Least operational overhead  

---

### 🚨 Common traps:
- ❌ EC2 instead of Lambda  
- ❌ Redshift instead of Athena  
- ❌ NAT instead of VPC Endpoint  
- ❌ Standard SQS when FIFO required  
- ❌ Manual credential handling instead of Secrets Manager  

---

# 💡 Final Mental Model

## Think in Layers:

Storage → S3

Compute → Lambda / EC2

Integration → SQS / SNS

Security → IAM / Secrets Manager

Networking → CloudFront / VPC Endpoint