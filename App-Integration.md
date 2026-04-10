# 🧠 AWS Application Integration Services Comparison

| Service | When to Use | Pros | Cons | Mgmt Overhead | Cost Model / Estimate |
|--------|------------|------|------|---------------|----------------------|
| **Amazon AppFlow** | Integrate SaaS apps (Salesforce, SAP, etc.) without code | No-code, secure, easy integration | Limited customization vs custom pipelines | 🟢 Very Low | Pay per flow + data volume |
| **AWS B2B Data Interchange** | EDI workflows (orders, invoices between businesses) | Fully managed EDI, scalable | Niche use case, complex standards | 🟡 Medium | Pay per transaction |
| **Amazon EventBridge** | Event-driven architectures (decoupled systems) | Serverless, integrates with AWS/SaaS, routing/filtering | Not for high-throughput streaming | 🟢 Very Low | Pay per event |
| **Managed Apache Airflow (MWAA)** | Workflow orchestration (data pipelines, ETL scheduling) | Familiar Airflow, managed infra | Still requires DAG management | 🟡 Medium | Pay for environment + compute |
| **Amazon MQ** | Legacy messaging (ActiveMQ/RabbitMQ apps) | Compatible with existing systems | Less scalable vs SQS/SNS | 🔴 High | Pay per broker instance |
| **Amazon SNS** | Pub/Sub messaging (fan-out notifications) | Push-based, scalable, multi-subscriber | No message persistence (limited) | 🟢 Very Low | Pay per request + delivery |
| **Amazon SQS** | Queue-based decoupling (microservices) | Durable, scalable, simple | Polling required, no ordering (standard) | 🟢 Very Low | Pay per request |
| **AWS Step Functions** | Orchestrate workflows (microservices, serverless apps) | Visual workflows, retries, error handling | Can become complex, cost at scale | 🟢 Low | Pay per state transition |
| **Amazon SWF** | Legacy workflow orchestration | Fine-grained control | Complex, largely replaced by Step Functions | 🔴 High | Pay per task |

---

# 🧩 Key Insights

## 1. Messaging Patterns (Core Concept)


Point-to-Point → SQS
Pub/Sub → SNS
Event Bus → EventBridge


- **SQS** = decouple services (queue)  
- **SNS** = broadcast messages (fan-out)  
- **EventBridge** = event routing between services  

---

## 2. Orchestration vs Messaging

| Type | Services |
|------|---------|
| **Messaging** | SQS, SNS, EventBridge, MQ |
| **Orchestration** | Step Functions, MWAA (Airflow), SWF |
| **Integration / Data Flow** | AppFlow, B2B Data Interchange |

---

## 3. Decision Patterns (Very Important)

- Need **decoupling with durability?** → SQS  
- Need **fan-out notifications?** → SNS  
- Need **event-driven architecture?** → EventBridge  
- Need **workflow orchestration?** → Step Functions  
- Need **data pipeline scheduling?** → Airflow (MWAA)  
- Need **legacy messaging (JMS/RabbitMQ)?** → Amazon MQ  

---

## 4. Service Comparison (Common Confusion)

| Feature | SQS | SNS | EventBridge |
|--------|-----|-----|-------------|
| Pattern | Queue | Pub/Sub | Event Bus |
| Message Delivery | Pull | Push | Push |
| Fan-out | ❌ | ✅ | ✅ |
| Persistence | ✅ | Limited | Limited |
| Filtering | ❌ | Limited | ✅ Advanced |

---

## 5. Cost Optimization Tips

- Use **SQS over MQ** unless legacy requirement  
- Use **EventBridge instead of SNS** for complex routing  
- Use **Step Functions Express** for high-throughput workflows  
- Avoid **polling-heavy designs** (cost + inefficiency)  

---

# 💡 Practical Rule of Thumb

- Default to **SQS + SNS + EventBridge** combo  
- Use **Step Functions** for orchestration  
- Use **Airflow (MWAA)** only for complex data pipelines  
- Avoid **SWF** unless maintaining legacy systems  