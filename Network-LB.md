# 🌐 AWS Load Balancer Types (ELB Family)

AWS has **4 main types** of load balancers:

1. **Application Load Balancer (ALB)** – Layer 7 (HTTP/HTTPS)  
2. **Network Load Balancer (NLB)** – Layer 4 (TCP/UDP)  
3. **Gateway Load Balancer (GWLB)** – Layer 3 (IP traffic inspection)  
4. **Classic Load Balancer (CLB)** – Legacy (avoid for new systems)

---

# 🧠 Comparison Table

| Type | Layer | Best For | Key Features | When to Use |
|------|------|---------|-------------|-------------|
| **ALB** | L7 (HTTP/HTTPS) | Web apps, APIs, microservices | Path-based routing, host routing, WebSockets | Modern web apps |
| **NLB** | L4 (TCP/UDP) | High performance, real-time apps | Ultra-low latency, static IP, millions req/sec | Gaming, VoIP |
| **GWLB** | L3 (IP) | Security appliances | Traffic inspection, firewall integration | Centralized security |
| **CLB** | L4/L7 | Legacy apps | Basic LB | Only for old systems |

---

# 🔍 Deep Dive + Use Cases

---

## 🔹 1. Application Load Balancer (ALB)

### ✅ What it does
- Routes traffic based on:
  - URL path (`/api`, `/images`)
  - Hostname (`api.example.com`)
- Works with HTTP/HTTPS only

---

### 🎯 When to use
- Microservices  
- REST APIs  
- Web applications  

---

### 💡 Key features
- Path-based routing  
- Host-based routing  
- WebSocket support  
- Integrates with Lambda  

---

### 🧪 Example

example.com → ALB
├── /api → ECS service
├── /images → S3
└── /auth → Lambda


---

### 🚨 Exam triggers
- “Path-based routing”  
- “Host-based routing”  
- “Microservices”  
- “HTTP/HTTPS only”

---

## 🔹 2. Network Load Balancer (NLB)

### ✅ What it does
- Routes traffic at **TCP/UDP level**
- No understanding of HTTP

---

### 🎯 When to use
- Real-time systems  
- Ultra-low latency  
- Non-HTTP protocols  

---

### 💡 Key features
- Static IP (important!)  
- Handles millions of requests/sec  
- Preserves source IP  

---

### 🧪 Example
- VoIP system (UDP)  
- Gaming server (TCP low latency)  
- Financial trading app  

---

### 🚨 Exam triggers
- “UDP”  
- “low latency”  
- “static IP required”  
- “high throughput”

---

## 🔹 3. Gateway Load Balancer (GWLB)

### ✅ What it does
- Routes traffic to **security appliances**
- Works at **network layer (L3)**

---

### 🎯 When to use
- Centralized security  
- Traffic inspection  
- Firewalls / IDS / IPS  

---

### 💡 Key features
- Transparent traffic routing  
- Works with third-party appliances  
- Uses **GENEVE protocol**

---

### 🧪 Example

Internet → GWLB → Firewall Appliance → VPC app


---

### 🚨 Exam triggers
- “traffic inspection”  
- “security appliance”  
- “firewall”  
- “inspection VPC”

---

## 🔹 4. Classic Load Balancer (CLB)

### ✅ What it does
- Old generation load balancer  

---

### 🎯 When to use
- Only for legacy systems  

---

### ❌ Limitations
- No advanced routing  
- No modern features  
- AWS recommends ALB/NLB instead  

---

### 🚨 Exam triggers
- Rarely correct answer  
- Usually distractor  

---

# 🧩 Key Decision Tree


Is it HTTP/HTTPS?
YES → ALB
NO →
Need ultra performance or UDP?
YES → NLB
NO →
Need traffic inspection?
YES → GWLB


---

# 🔥 Real-World Architecture Examples

## 🌍 1. Modern Web App

User → CloudFront → ALB → ECS / Lambda


---

## 🎮 2. Gaming Backend

User → NLB → EC2 (game servers)


---

## 🔐 3. Security Inspection

User → GWLB → Firewall → App


---

# 🧠 Hidden Exam Insights (VERY IMPORTANT)

### ⚡ ALB vs NLB
| Requirement | Choose |
|------------|--------|
| HTTP routing | ALB |
| TCP/UDP | NLB |
| Static IP | NLB |
| Lambda integration | ALB |

---

### ⚡ GWLB Special Case
- Only used when:
  - You see **“inspection”**, **“firewall”**, **“appliance”**

---

### ⚡ Common traps
- ❌ Choosing ALB for UDP → wrong  
- ❌ Choosing NLB for path routing → wrong  
- ❌ Choosing CLB → usually wrong  

---

# 💡 Practical Rule of Thumb

- Default → **ALB**  
- Need performance / TCP / UDP → **NLB**  
- Need security inspection → **GWLB**  
- Avoid → **CLB**  