# 🔐 AWS Security, Identity & Compliance — Use Cases & When to Use

This guide explains **what each service does**, **when to use it**, and **real-world examples** (very useful for interviews + architecture decisions).

---

## 🔑 Identity & Access Management (Core Layer)

### **IAM**
- **What**: Core access control (users, roles, policies)
- **When to use**: Always — foundation of AWS security
- **Use cases**:
  - Give EC2 permission to access S3 (IAM Role)
  - Restrict developers to read-only access
- ✅ **Rule**: Always use roles, not long-term credentials

---

### **IAM Identity Center (SSO)**
- **What**: Centralized workforce access across accounts/apps
- **When to use**: Multi-account environments, enterprise SSO
- **Use cases**:
  - Employees log in once → access multiple AWS accounts
  - Integrate with Azure AD / Okta

---

### **Amazon Cognito**
- **What**: User authentication for apps (customers)
- **When to use**: Public-facing apps with user login
- **Use cases**:
  - Mobile app login (Google/Facebook/email)
  - Issue JWT tokens for APIs

---

### **Amazon Verified Permissions**
- **What**: Fine-grained app authorization (policy-based)
- **When to use**: Complex app-level permissions
- **Use cases**:
  - “User A can edit only their own documents”
  - Role-based access in SaaS apps

---

## 🔐 Encryption & Key Management

### **AWS KMS (Key Management Service)**
- **What**: Manage encryption keys
- **When to use**: Encrypt data at rest (default choice)
- **Use cases**:
  - Encrypt S3, EBS, RDS
  - Application-level encryption

---

### **CloudHSM**
- **What**: Dedicated hardware security modules
- **When to use**: Strict compliance (FIPS, financial)
- **Use cases**:
  - Banks managing sensitive encryption keys
  - Full control over crypto operations

---

### **AWS Private CA**
- **What**: Internal certificate authority
- **When to use**: Internal TLS certificates
- **Use cases**:
  - Issue certs for internal services
  - mTLS between microservices

---

### **AWS Payment Cryptography**
- **What**: Payment-specific encryption (card data)
- **When to use**: Payment systems (PCI DSS)
- **Use cases**:
  - Encrypt credit card transactions
  - Manage payment keys

---

## 🔑 Secrets & Certificate Management

### **Secrets Manager**
- **What**: Store & rotate secrets (passwords, API keys)
- **When to use**: Any sensitive credentials
- **Use cases**:
  - Rotate DB passwords automatically
  - Store API tokens securely

---

### **Certificate Manager (ACM)**
- **What**: Manage SSL/TLS certificates
- **When to use**: HTTPS endpoints
- **Use cases**:
  - Enable HTTPS for CloudFront / ALB
  - Auto-renew certificates

---

## 🛡️ Threat Detection & Security Monitoring

### **GuardDuty**
- **What**: Threat detection (ML-based)
- **When to use**: Always enable (low effort, high value)
- **Use cases**:
  - Detect compromised EC2 instance
  - Identify suspicious API calls

---

### **Amazon Inspector**
- **What**: Vulnerability scanning
- **When to use**: Continuous security scanning
- **Use cases**:
  - Scan EC2 for CVEs
  - Scan container images

---

### **Amazon Macie**
- **What**: Data security (PII detection)
- **When to use**: Sensitive data in S3
- **Use cases**:
  - Detect exposed personal data
  - Identify public S3 buckets with sensitive content

---

### **AWS Detective**
- **What**: Investigate security incidents
- **When to use**: After GuardDuty findings
- **Use cases**:
  - Trace attacker activity
  - Analyze root cause

---

### **Security Hub**
- **What**: Central security dashboard
- **When to use**: Aggregate all security findings
- **Use cases**:
  - View GuardDuty + Inspector + Macie in one place
  - Prioritize vulnerabilities

---

### **Security Hub CSPM**
- **What**: Automated security posture checks
- **When to use**: Continuous compliance monitoring
- **Use cases**:
  - Check against CIS benchmarks
  - Detect misconfigurations

---

### **Security Lake**
- **What**: Centralized security data lake
- **When to use**: Large-scale security analytics
- **Use cases**:
  - Store logs from multiple accounts
  - Run analytics on security data

---

## 🚨 Incident Response & Recovery

### **AWS Security Incident Response**
- **What**: Managed incident response support
- **When to use**: Critical workloads
- **Use cases**:
  - Respond to security breaches
  - Get AWS expert help

---

### **AWS Audit Manager**
- **What**: Automates compliance audits
- **When to use**: Compliance frameworks (SOC2, HIPAA)
- **Use cases**:
  - Generate audit reports
  - Track control effectiveness

---

### **AWS Artifact**
- **What**: Compliance reports (AWS side)
- **When to use**: Compliance documentation
- **Use cases**:
  - Download SOC reports
  - Review AWS certifications

---

## 🔥 Network & Application Protection

### **AWS WAF**
- **What**: Web application firewall
- **When to use**: Public web apps/APIs
- **Use cases**:
  - Block SQL injection/XSS
  - Rate limit malicious traffic

---

### **AWS Shield**
- **What**: DDoS protection
- **When to use**: Always (basic auto-enabled)
- **Use cases**:
  - Protect against volumetric attacks
  - Advanced protection for critical apps

---

### **AWS Firewall Manager**
- **What**: Central firewall rule management
- **When to use**: Multi-account environments
- **Use cases**:
  - Enforce WAF rules across accounts
  - Manage security policies centrally

---

## 🏢 Enterprise & Resource Sharing

### **AWS Directory Service**
- **What**: Managed Active Directory
- **When to use**: Windows / enterprise apps
- **Use cases**:
  - Domain-joined EC2 instances
  - LDAP authentication

---

### **AWS Resource Access Manager (RAM)**
- **What**: Share resources across accounts
- **When to use**: Multi-account setups
- **Use cases**:
  - Share VPC subnets
  - Share Transit Gateway

---

## 🔐 DevSecOps & Code Security

### **AWS Signer**
- **What**: Code signing service
- **When to use**: Secure software distribution
- **Use cases**:
  - Sign Lambda code
  - Verify firmware integrity

---

### **AWS Security Agent**
- **What**: App security during development lifecycle
- **When to use**: DevSecOps pipelines
- **Use cases**:
  - Detect vulnerabilities during build
  - Secure CI/CD pipelines

---

# 🧩 Key Security Layers (Very Important)

## Defense-in-Depth Model


IAM → Encryption (KMS) → Network (WAF/Shield) → Detection (GuardDuty) → Monitoring (Security Hub)


---

# ⚖️ Quick Decision Guide

| Need | Service |
|------|--------|
| Access control | IAM / Identity Center |
| App user login | Cognito |
| Encryption keys | KMS |
| Secrets | Secrets Manager |
| Threat detection | GuardDuty |
| Vulnerability scanning | Inspector |
| Sensitive data discovery | Macie |
| Security dashboard | Security Hub |
| Compliance reporting | Audit Manager / Artifact |
| DDoS protection | Shield |
| Web firewall | WAF |

---

# 💡 Practical Rule of Thumb

- Always enable: **IAM + KMS + CloudTrail + GuardDuty + Security Hub**
- Use **Cognito** for user apps, **IAM** for AWS access
- Use **Secrets Manager**, never hardcode credentials
- Use **WAF + Shield** for any public-facing app
- Think in layers: **Prevent → Detect → Respond**