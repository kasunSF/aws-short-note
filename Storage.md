# 🧠 AWS Storage Services Comparison

| Service | When to Use | Pros | Cons | Mgmt Overhead | Cost Model / Estimate |
|--------|------------|------|------|---------------|----------------------|
| **AWS Backup** | Centralized backup across AWS services | Unified backup policy, automation, compliance-ready | Not a storage layer itself | 🟢 Very Low | Pay per backup storage + restore |
| **Amazon EFS** | Shared file system for Linux workloads | Fully managed, scalable, multi-AZ, POSIX compliant | Higher cost vs EBS, latency higher than local disk | 🟢 Low | Pay per GB/month + throughput |
| **AWS Elastic Disaster Recovery (DRS)** | Disaster recovery (replication + failover) | Low-cost standby, fast recovery (RTO/RPO) | Setup complexity, not for primary storage | 🟡 Medium | Pay for replication storage + minimal compute |
| **Amazon FSx** | Managed file systems (Windows, Lustre, NetApp, OpenZFS) | Optimized for specific workloads, high performance | More complex selection, higher cost | 🟡 Medium | Pay per storage + throughput |
| **Recycle Bin** | Protect against accidental deletion | Simple safety net, retention policies | Limited to supported resources | 🟢 Very Low | Minimal (storage retention cost) |
| **Amazon S3** | Object storage (data lake, backups, static content) | Infinite scale, durable (11 9s), low cost, event integration | Not suitable for low-latency file systems | 🟢 Very Low | Pay per GB stored + requests |
| **S3 Glacier** | Long-term archive storage | Extremely cheap, durable | Slow retrieval (minutes–hours) | 🟢 Very Low | Very low storage cost + retrieval fees |
| **AWS Storage Gateway** | Hybrid storage (on-prem ↔ AWS) | Seamless integration, supports file/block/tape | Requires on-prem setup | 🟡 Medium | Pay per gateway + storage usage |

---

# 🧩 Key Insights

## 1. Storage Types (Very Important)

| Type | Service |
|------|--------|
| **Object Storage** | S3, Glacier |
| **File Storage** | EFS, FSx |
| **Backup / DR** | AWS Backup, Elastic DR |
| **Hybrid** | Storage Gateway |
| **Protection** | Recycle Bin |

---

## 2. Performance vs Cost Spectrum


Fastest / Expensive → FSx / EFS
Balanced → S3
Cheapest → Glacier


---

## 3. Key Decision Patterns

- Need **shared file system (Linux)?** → EFS  
- Need **Windows file system?** → FSx (Windows)  
- Need **high-performance HPC?** → FSx for Lustre  
- Need **object storage / data lake?** → S3  
- Need **archive storage?** → Glacier  
- Need **backup automation?** → AWS Backup  
- Need **disaster recovery?** → Elastic DR  
- Need **on-prem integration?** → Storage Gateway  

---

## 4. Common Use Cases

| Scenario | Best Choice |
|---------|------------|
| Static website hosting | S3 (+ CloudFront) |
| Data lake | S3 |
| Backup storage | S3 + Glacier |
| Shared app files | EFS |
| Windows shared drive | FSx |
| Long-term archive (years) | Glacier |
| Hybrid storage | Storage Gateway |
| Disaster recovery | Elastic DR |

---

## 5. Cost Optimization Tips

- Use **S3 lifecycle policies** → move to Glacier  
- Use **EFS lifecycle (IA tier)** for infrequent access  
- Use **FSx only when needed** (specialized workloads)  
- Use **Glacier Deep Archive** for cheapest long-term storage  
- Combine **AWS Backup + S3/Glacier** for compliance  

---

# 💡 Practical Rule of Thumb

- Default → **S3**  
- File system needed → **EFS / FSx**  
- Archive → **Glacier**  
- DR → **Elastic Disaster Recovery**  
- Hybrid → **Storage Gateway**  