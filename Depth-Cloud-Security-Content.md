# 🛡️ Cloud Security & AWS Security — Ultimate Interview Preparation Guide

> **Last Updated:** April 2026 | **Target:** Cloud Security Engineer / AWS Security Specialist Interviews
> **Difficulty Levels:** 🟢 Entry | 🟡 Intermediate | 🔴 Advanced

---

## 📑 Table of Contents

- [PART 1 — CYBERSECURITY FUNDAMENTALS](#part-1--cybersecurity-fundamentals)
  - [1.1 Core Concepts (CIA Triad, Risk)](#11--core-concepts)
  - [1.2 Network Security (Firewalls, IDS/IPS)](#12--network-security)
  - [1.3 Encryption & Cryptography](#13--encryption--cryptography)
  - [1.4 Authentication & Access Control](#14--authentication--access-control)
  - [1.5 Threat Landscape & Attack Types](#15--threat-landscape--attack-types)
  - [1.6 Incident Response & Forensics](#16--incident-response--forensics)
  - [1.7 Compliance & Governance (GRC)](#17--compliance--governance-grc)
  - [1.8 Zero Trust Architecture](#18--zero-trust-architecture)
  - [1.9 AI/ML Security (Trending 2026)](#19--aiml-security-trending-2026)
- [PART 2 — AWS CLOUD SECURITY](#part-2--aws-cloud-security)
  - [2.1 AWS Shared Responsibility Model](#21--aws-shared-responsibility-model)
  - [2.2 AWS IAM](#22--aws-iam-identity--access-management)
  - [2.3 AWS KMS](#23--aws-kms-key-management-service)
  - [2.4 VPC Security](#24--vpc-security-security-groups--nacls)
  - [2.5 AWS GuardDuty](#25--aws-guardduty-threat-detection)
  - [2.6 AWS Security Hub](#26--aws-security-hub)
  - [2.7 AWS WAF & Shield](#27--aws-waf--shield)
  - [2.8 AWS CloudTrail & Config](#28--aws-cloudtrail--config)
  - [2.9 Data Protection in AWS](#29--data-protection-in-aws)
  - [2.10 Incident Response in AWS](#210--incident-response-in-aws)
  - [2.11 Compliance in AWS](#211--compliance-in-aws)
- [PART 3 — SCENARIO-BASED QUESTIONS](#part-3--scenario-based-questions)
- [PART 4 — QUICK CHEAT SHEETS](#part-4--quick-cheat-sheets)

---

# PART 1 — CYBERSECURITY FUNDAMENTALS

---

## 1.1 🟢 Core Concepts

### Q: What is the CIA Triad and why is it important?

| Pillar | Meaning | Example |
|---|---|---|
| **Confidentiality** | Only authorized users can access data | Encryption, Access Controls |
| **Integrity** | Data is accurate and untampered | Hashing, Digital Signatures |
| **Availability** | Data/services are accessible when needed | Redundancy, DDoS Protection |

> 💡 **Interview Tip:** The CIA Triad is the **foundation of ALL security decisions**.
> Every control you implement maps back to one or more of these pillars.

---

### Q: What is the difference between a Threat, Vulnerability, and Risk?

```
┌─────────────────────────────────────────────────────────────┐
│  RISK = THREAT × VULNERABILITY × IMPACT                    │
│                                                             │
│  🔴 Threat        → Potential danger (malware, hacker)      │
│  🟡 Vulnerability → Weakness that can be exploited          │
│  🟢 Risk          → Likelihood + Impact of exploitation     │
└─────────────────────────────────────────────────────────────┘
```

- **Threat:** Any potential danger that can exploit a vulnerability (e.g., ransomware, phishing, insider threat)
- **Vulnerability:** A weakness in a system, network, or process (e.g., unpatched software, open port)
- **Risk:** The probability of a threat exploiting a vulnerability multiplied by the potential business impact

---

### Q: What is Defense in Depth?

A layered security approach where multiple controls protect assets at each layer:

```
Layer 1:  Physical Security       → Badges, Cameras, Locks
Layer 2:  Perimeter Security      → Firewalls, DMZ
Layer 3:  Network Security        → IDS/IPS, Segmentation
Layer 4:  Host Security           → Antivirus, Hardening
Layer 5:  Application Security    → WAF, Input Validation
Layer 6:  Data Security           → Encryption, DLP
Layer 7:  Policies & Awareness    → Training, SOPs
```

> 💡 **Key Principle:** If one layer fails, the next layer catches the threat.

---

### Q: What is the Principle of Least Privilege (PoLP)?

- Users/services should have **only the minimum permissions** needed to perform their job
- **Why:** Reduces attack surface, limits blast radius of compromised accounts
- **AWS Implementation:** IAM policies with specific actions & resources, Permission Boundaries, SCPs
- **Example:** A developer who only needs to read S3 logs should NOT have `s3:*` (full S3 access)

---

### Q: What is AAA in security?

| Component | Meaning | Example |
|---|---|---|
| **Authentication** | Verify WHO you are | Username/password, MFA, Certificates |
| **Authorization** | Verify WHAT you can do | IAM policies, RBAC, ABAC |
| **Accounting** | Track WHAT you did | Audit logs, CloudTrail, SIEM |

---

## 1.2 🟡 Network Security

### Q: What is a Firewall? What are the types?

A firewall is a **barrier between trusted and untrusted networks** that filters traffic based on security rules.

| Type | How It Works | Use Case |
|---|---|---|
| **Packet-Filtering** | Examines packet headers (IP, port) | Basic perimeter defense |
| **Stateful** | Tracks full connection state | Tracks TCP sessions end-to-end |
| **Proxy Firewall** | Intercepts client-server traffic | Application-level filtering |
| **NGFW (Next-Gen)** | Deep Packet Inspection + IPS + App Awareness | Modern enterprise security |

---

### Q: What is the difference between IDS and IPS?

| Feature | IDS (Intrusion Detection) | IPS (Intrusion Prevention) |
|---|---|---|
| **Action** | ⚠️ Detects & Alerts | 🛑 Detects & Blocks |
| **Mode** | Passive (monitor only) | Active (inline blocking) |
| **Placement** | Out-of-band (mirror/SPAN port) | Inline (in the traffic path) |
| **Response** | Admin must respond manually | Automated real-time response |
| **Risk** | Threats may pass through | May cause false-positive blocks |
| **Analogy** | Security camera 📹 | Security guard 💂 |

> 💡 **Interview Tip:** "IDS is a security camera, IPS is a security guard."

---

### Q: What is a DMZ (Demilitarized Zone)?

A DMZ is a network segment between the public internet and the internal network.
It hosts public-facing services while isolating the internal network.

```
Internet  ──►  [Firewall 1]  ──►  DMZ Zone  ──►  [Firewall 2]  ──►  Internal Network
                                       │
                                  Web Server
                                  Mail Server
                                  DNS Server
```

---

### Q: What is Network Segmentation vs Microsegmentation?

| Feature | Network Segmentation | Microsegmentation |
|---|---|---|
| **Scope** | Divides network into large segments (VLANs) | Granular isolation of individual workloads |
| **Implementation** | Routers, switches, firewalls | Software-defined (SDN), host-based agents |
| **Use Case** | Separate departments, environments | Zero Trust enforcement, container security |
| **AWS Equivalent** | VPC, Subnets | Security Groups per resource |

---

### Q: What is a VPN and what types exist?

| Type | Description | Use Case |
|---|---|---|
| **Site-to-Site VPN** | Connects two networks securely over the internet | Office to AWS VPC |
| **Remote Access VPN** | Individual users connect to corporate network | Remote employees |
| **SSL/TLS VPN** | Browser-based VPN using HTTPS | Quick access without client software |
| **IPSec VPN** | Network-layer encrypted tunnel | High-security site-to-site connections |

---

## 1.3 🟡 Encryption & Cryptography

### Q: Explain Symmetric vs Asymmetric Encryption

| Feature | Symmetric | Asymmetric |
|---|---|---|
| **Keys** | 1 shared key (encrypt & decrypt) | 2 keys (public + private) |
| **Speed** | ⚡ Fast | 🐢 Slower |
| **Use Case** | Bulk data encryption | Key exchange, digital signatures |
| **Examples** | AES-256, DES, 3DES, ChaCha20 | RSA-2048, ECC, Diffie-Hellman |
| **Key Problem** | How to securely share the key? | Computationally expensive |

> 💡 **Real-world combo:** TLS/SSL uses **asymmetric** for key exchange,
> then **symmetric** (AES) for fast data transfer.

---

### Q: What is the difference between Encryption and Hashing?

| Feature | Encryption | Hashing |
|---|---|---|
| **Reversible?** | ✅ Yes (with key) | ❌ No (one-way function) |
| **Purpose** | Confidentiality | Integrity verification |
| **Output Size** | Varies with input size | Fixed-length output always |
| **Examples** | AES-256, RSA | SHA-256, SHA-3, bcrypt, MD5 |
| **Use Case** | Protect data in transit/at rest | Password storage, file integrity |

---

### Q: What is TLS/SSL and how does the TLS Handshake work?

```
CLIENT                                          SERVER
  │                                               │
  │──── 1. ClientHello (supported ciphers) ──────►│
  │                                               │
  │◄─── 2. ServerHello (chosen cipher +           │
  │         server certificate) ─────────────────│
  │                                               │
  │──── 3. Key Exchange (pre-master secret,       │
  │         encrypted with server's public key) ─►│
  │                                               │
  │◄══► 4. Both derive symmetric session key      │
  │                                               │
  │◄══► 5. Encrypted communication begins ═══════►│
  │         (using AES symmetric encryption)      │
```

---

### Q: What is PKI (Public Key Infrastructure)?

| Component | Role |
|---|---|
| **Certificate Authority (CA)** | Issues and verifies digital certificates |
| **Registration Authority (RA)** | Verifies identity before CA issues certificate |
| **Digital Certificate** | Binds a public key to an entity's identity |
| **Certificate Revocation List (CRL)** | List of certificates no longer trusted |
| **OCSP** | Online protocol to check certificate validity in real-time |

---

## 1.4 🟡 Authentication & Access Control

### Q: What is MFA (Multi-Factor Authentication)?

MFA requires **two or more** verification factors from different categories:

| Factor Type | What It Is | Example |
|---|---|---|
| **Something you KNOW** | Knowledge factor | Password, PIN, Security question |
| **Something you HAVE** | Possession factor | Phone OTP, Hardware token, Smart card |
| **Something you ARE** | Biometric factor | Fingerprint, Face ID, Retina scan |

> 💡 **Why MFA matters:** MFA blocks **99.9% of automated attacks** (Microsoft research).

---

### Q: Explain RBAC vs ABAC

| Feature | RBAC (Role-Based) | ABAC (Attribute-Based) |
|---|---|---|
| **Access Based On** | User's role/group | Attributes (user, resource, environment, time) |
| **Flexibility** | Moderate | Highly granular & dynamic |
| **Scalability** | Role explosion in large orgs | Scales well with policy engine |
| **Example** | "Admins can access all servers" | "Allow if dept=Finance AND time=9-5" |
| **AWS Mapping** | IAM Groups & Roles | IAM Condition Keys, Resource Tags |

---

### Q: What is SSO (Single Sign-On)?

- Users authenticate **once** and gain access to **multiple applications**
- **Protocols:** SAML 2.0, OAuth 2.0, OpenID Connect (OIDC)
- **Benefits:** Centralized authentication, reduced password fatigue
- **AWS Service:** AWS IAM Identity Center (formerly AWS SSO)

---

### Q: OAuth 2.0 vs SAML vs OIDC

| Protocol | Purpose | Use Case |
|---|---|---|
| **OAuth 2.0** | Authorization (what you can do) | Third-party app access to APIs |
| **SAML 2.0** | Authentication + Authorization | Enterprise SSO (web browser) |
| **OIDC** | Authentication (who you are) | Modern apps, mobile, built on OAuth 2.0 |

---

## 1.5 🔴 Threat Landscape & Attack Types

### Q: Explain the top attack types and their mitigations

| Attack | Description | Mitigation |
|---|---|---|
| **Phishing** | Fake emails/sites to steal credentials | Email filtering, MFA, User training |
| **SQL Injection** | Malicious SQL in input fields | Input validation, Parameterized queries, WAF |
| **XSS** | Inject malicious scripts into web pages | Output encoding, CSP headers, WAF |
| **DDoS** | Overwhelm servers with traffic | CDN, Rate limiting, AWS Shield |
| **MITM** | Intercept communication between 2 parties | TLS/SSL, Certificate pinning, HSTS |
| **Ransomware** | Encrypt victim's data for ransom | Backups, EDR, Patch management |
| **Privilege Escalation** | Gain higher permissions than authorized | Least privilege, Monitoring, Patching |
| **Insider Threat** | Malicious or negligent internal user | DLP, UEBA, Access reviews |
| **Supply Chain Attack** | Compromise through third-party software | Vendor assessment, SBOMs, Code signing |
| **Credential Stuffing** | Automated login using stolen credentials | MFA, Rate limiting, Anomaly detection |
| **DNS Spoofing** | Redirect users to malicious sites via DNS | DNSSEC, DNS monitoring |
| **Zero-Day Exploit** | Attack using unknown vulnerability | EDR, Behavioral analysis, Virtual patching |

---

### Q: What is the MITRE ATT&CK Framework?

A knowledge base of adversary **tactics, techniques, and procedures (TTPs)**:

```
Tactic (WHY)          → Technique (HOW)                → Procedure (SPECIFIC EXAMPLE)
─────────────────────────────────────────────────────────────────────────────────────
Initial Access        → Phishing                       → Spearphishing email with link
Execution             → Command-Line Interface          → PowerShell script execution
Persistence           → Registry Run Keys               → Add malware to startup registry
Privilege Escalation  → Exploitation of Vulnerability   → CVE-2024-XXXX kernel exploit
Lateral Movement      → Remote Desktop Protocol         → RDP using stolen credentials
Exfiltration          → Exfiltration Over C2 Channel    → DNS tunneling to extract data
```

---

### Q: What is the OWASP Top 10?

| # | Vulnerability | Description |
|---|---|---|
| 1 | **Broken Access Control** | Users act beyond intended permissions |
| 2 | **Cryptographic Failures** | Weak/missing encryption of sensitive data |
| 3 | **Injection** | SQL, NoSQL, OS, LDAP injection attacks |
| 4 | **Insecure Design** | Flaws in architecture/design patterns |
| 5 | **Security Misconfiguration** | Default configs, unnecessary features enabled |
| 6 | **Vulnerable Components** | Outdated libraries with known CVEs |
| 7 | **Authentication Failures** | Broken auth, session management issues |
| 8 | **Software & Data Integrity** | Unverified updates, CI/CD pipeline compromise |
| 9 | **Logging & Monitoring Failures** | Insufficient logging to detect breaches |
| 10 | **SSRF** | Server-Side Request Forgery |

---

## 1.6 🔴 Incident Response & Forensics

### Q: What are the phases of Incident Response (NIST)?

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  NIST Incident Response Lifecycle (SP 800-61)                                │
│                                                                              │
│  1. PREPARATION        → Policies, tools, team roles, playbooks, training    │
│  2. DETECTION/ANALYSIS → SIEM alerts, triage, severity classification        │
│  3. CONTAINMENT        → Short-term (isolate) + Long-term (patch/rebuild)   │
│  4. ERADICATION        → Remove threat, root cause analysis (RCA)           │
│  5. RECOVERY           → Restore systems, verify integrity, monitor closely  │
│  6. LESSONS LEARNED    → Post-incident review, update runbooks & controls    │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

### Q: What are MTTD and MTTR?

| Metric | Full Form | Meaning |
|---|---|---|
| **MTTD** | Mean Time to Detect | Average time to discover a security incident |
| **MTTR** | Mean Time to Respond | Average time from detection to full resolution |
| **MTTC** | Mean Time to Contain | Average time to stop an incident from spreading |

> 💡 IBM's Cost of a Data Breach Report: Organizations with MTTD < 200 days
> save **$1.12M** on average per breach.

---

### Q: What is a SIEM? Name examples.

**SIEM** (Security Information and Event Management) — collects, aggregates,
and analyzes log data for real-time threat detection.

| SIEM Tool | Provider |
|---|---|
| Splunk | Splunk/Cisco |
| Microsoft Sentinel | Microsoft |
| IBM QRadar | IBM |
| Amazon Security Lake | AWS |
| Elastic Security | Elastic |
| Google Chronicle | Google |

---

## 1.7 🔴 Compliance & Governance (GRC)

### Q: Key compliance frameworks and their focus

| Framework | Focus Area | Key Requirement |
|---|---|---|
| **GDPR** | EU Data Privacy | Data subject rights, breach notification (72 hrs) |
| **HIPAA** | US Healthcare Data | PHI protection, encryption, access controls, BAAs |
| **SOC 2** | Service Organizations | Security, Availability, Confidentiality, Privacy |
| **ISO 27001** | Global InfoSec | ISMS implementation, risk assessment |
| **PCI DSS** | Payment Card Data | Cardholder encryption, segmentation, pen testing |
| **NIST CSF** | US Cybersecurity | Identify, Protect, Detect, Respond, Recover |
| **NIST 800-53** | US Federal Systems | Comprehensive security control catalog |
| **CIS Benchmarks** | System Hardening | Configuration best practices for OS, cloud |
| **FedRAMP** | US Gov Cloud | Standardized cloud security assessment |

---

## 1.8 🔴 Zero Trust Architecture

### Q: What is Zero Trust? How would you implement it?

**Core Principle: "Never Trust, Always Verify"**

```
Traditional Perimeter Model:        Zero Trust Model:
┌─────────────────────┐             ┌─────────────────────┐
│  INSIDE = TRUSTED   │             │  NO IMPLICIT TRUST  │
│  ─ ─ ─ ─ ─ ─ ─ ─   │             │                     │
│  OUTSIDE = UNTRUSTED│             │  Every request:     │
│                     │             │  ✓ Verify Identity  │
│  Once inside,       │             │  ✓ Verify Device    │
│  full access        │             │  ✓ Verify Context   │
│  (castle & moat)    │             │  ✓ Least Privilege  │
│                     │             │  ✓ Continuous Auth  │
└─────────────────────┘             └─────────────────────┘
```

**Implementation Pillars:**

| Pillar | Implementation | AWS Service |
|---|---|---|
| **1. Strong Identity** | MFA for all, SSO, passwordless | IAM, IAM Identity Center |
| **2. Least Privilege** | Just-in-time access, micro-permissions | IAM Policies, Permission Boundaries |
| **3. Microsegmentation** | Isolate workloads, segment networks | Security Groups, VPC, PrivateLink |
| **4. Continuous Monitoring** | Real-time logging, behavioral analytics | GuardDuty, CloudTrail, Security Hub |
| **5. Device Trust** | Endpoint posture assessment | AWS Verified Access |
| **6. Encrypt Everything** | Data at rest + in transit | KMS, ACM, TLS everywhere |
| **7. Assume Breach** | Plan for compromise, limit blast radius | IR plans, automation |

---

## 1.9 🔴 AI/ML Security (Trending 2026)

### Q: What are the security risks of AI/ML systems?

| Risk | Description | Mitigation |
|---|---|---|
| **Adversarial Attacks** | Manipulating inputs to fool ML models | Adversarial training, input validation |
| **Data Poisoning** | Injecting malicious data into training sets | Data validation, pipeline monitoring |
| **Model Theft** | Extracting model parameters via API probing | Rate limiting, API authentication |
| **Prompt Injection** | Tricking LLMs into unintended actions | Input sanitization, guardrails |
| **Data Leakage** | Models memorizing and exposing training data | Differential privacy, data anonymization |
| **Model Drift** | Model accuracy degrades over time | Monitoring, automated retraining |
| **Supply Chain** | Compromised pre-trained models or libraries | Model provenance, code signing, SBOMs |

> 💡 **2026 Trend:** AI/ML security is now the **#1 in-demand skill** in cybersecurity job listings.

---

# PART 2 — AWS CLOUD SECURITY

---

## 2.1 🟢 AWS Shared Responsibility Model

### Q: Explain the AWS Shared Responsibility Model

```
┌───────────────────────────────────────────────────────────────────┐
│                  SHARED RESPONSIBILITY MODEL                      │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  👤 CUSTOMER Responsibility ("Security IN the Cloud"):            │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  • Customer Data ownership & classification                 │  │
│  │  • Encryption (at rest & in transit)                        │  │
│  │  • IAM (Users, Roles, Policies, MFA)                        │  │
│  │  • Operating System Patching (EC2)                          │  │
│  │  • Network Configuration (SGs, NACLs, Route Tables)         │  │
│  │  • Application-level Security                               │  │
│  │  • Firewall rules & configurations                          │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ☁️  AWS Responsibility ("Security OF the Cloud"):                 │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  • Physical Data Center Security                            │  │
│  │  • Hardware & Networking Infrastructure                     │  │
│  │  • Hypervisor & Virtualization Layer                        │  │
│  │  • Global Infrastructure (Regions, AZs, Edge Locations)     │  │
│  │  • Managed Service Infrastructure (RDS engine, Lambda, etc) │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ⚠️  NOTE: Responsibility SHIFTS based on service type:            │
│     IaaS (EC2) → Customer manages more                            │
│     PaaS (RDS) → Shared management                                │
│     SaaS (S3)  → AWS manages more                                 │
└───────────────────────────────────────────────────────────────────┘
```

> 💡 **This is the #1 most asked AWS security question.** Master it.

---

## 2.2 🟢 AWS IAM (Identity & Access Management)

### Q: What is AWS IAM and its components?

| Component | Description | Example |
|---|---|---|
| **Users** | Individual identities with permanent credentials | `john.doe` developer account |
| **Groups** | Collection of users sharing permissions | `DevOps-Team`, `Security-Team` |
| **Roles** | Temporary credentials for trusted entities | EC2 instance accessing S3 |
| **Policies** | JSON documents defining Allow/Deny permissions | Inline, Managed policies |
| **Permission Boundary** | Maximum permissions an entity CAN have | Limit delegated admin scope |
| **Identity Provider** | External identity source | Okta, Active Directory via SAML/OIDC |

---

### Q: IAM Role vs IAM User

| Feature | IAM User | IAM Role |
|---|---|---|
| **Credentials** | Permanent (password + access key) | Temporary (STS tokens, auto-expire) |
| **Used By** | Humans, long-running applications | Services, cross-account, federated users |
| **Best For** | Individual human identity | Service-to-service, temporary access |
| **Security** | Requires manual key rotation | Auto-expiring tokens (15min - 12hrs) |
| **Recommendation** | Minimize usage | ✅ **Preferred for all non-human access** |

---

### Q: What is an IAM Policy? Explain the structure.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadOnly",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-secure-bucket",
        "arn:aws:s3:::my-secure-bucket/*"
      ],
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "203.0.113.0/24"
        },
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    }
  ]
}
```

| Field | Purpose |
|---|---|
| **Version** | Policy language version (always `2012-10-17`) |
| **Sid** | Optional statement identifier |
| **Effect** | `Allow` or `Deny` (Deny always wins) |
| **Action** | AWS API actions permitted/denied |
| **Resource** | ARN of the target resource(s) |
| **Condition** | Optional: IP, MFA, tags, time, encryption, etc. |

---

### Q: IAM Policy Evaluation Logic

```
┌─────────────────────────────────────────────────────────┐
│            IAM POLICY EVALUATION FLOW                   │
│                                                         │
│  1. Start: DENY by default (implicit deny)              │
│           │                                             │
│  2. Check: Any EXPLICIT DENY?                           │
│           │── YES ──► 🛑 DENIED (explicit deny wins)    │
│           │── NO  ──▼                                   │
│  3. Check: Any EXPLICIT ALLOW?                          │
│           │── YES ──► ✅ ALLOWED                         │
│           │── NO  ──► 🛑 DENIED (implicit deny)         │
│                                                         │
│  KEY RULE: Explicit DENY always beats Explicit ALLOW    │
└─────────────────────────────────────────────────────────┘
```

---

### Q: IAM Best Practices (Top 10)

```
 1.  ✅ Enable MFA for ALL users (especially root account)
 2.  ✅ Use Least Privilege — grant minimum required permissions
 3.  ✅ Prefer Roles over long-term access keys
 4.  ✅ Rotate credentials regularly (90-day max)
 5.  ✅ Use IAM Access Analyzer to find unused/excessive permissions
 6.  ✅ NEVER use root account for daily operations
 7.  ✅ Apply Permission Boundaries for delegated administration
 8.  ✅ Enable CloudTrail to audit ALL IAM actions
 9.  ✅ Use AWS Organizations + SCPs for account-level guardrails
10.  ✅ Implement ABAC (tag-based access control) for scalability
```

---

### Q: What is STS (Security Token Service)?

STS provides **temporary security credentials**:

| API Call | Use Case |
|---|---|
| **AssumeRole** | Assume an IAM role (cross-account, service access) |
| **AssumeRoleWithSAML** | Federated access via SAML identity provider |
| **AssumeRoleWithWebIdentity** | Federated access via OIDC provider |
| **GetSessionToken** | Temporary credentials for MFA-protected API calls |

> Token contains: `Access Key ID` + `Secret Access Key` + `Session Token` + `Expiration`

---

## 2.3 🟡 AWS KMS (Key Management Service)

### Q: What is AWS KMS? Explain Envelope Encryption.

AWS KMS is a managed service for creating and controlling encryption keys.

```
ENVELOPE ENCRYPTION:

   Customer Master Key (CMK) — lives in KMS, NEVER leaves
         │
         ▼  encrypts/decrypts
   ┌──────────────────┐
   │  Data Key        │ ──encrypts──► YOUR ACTUAL DATA
   │  (plaintext)     │
   └──────────────────┘
         │
         ▼
   ┌──────────────────┐
   │  Encrypted       │  (stored alongside your encrypted data)
   │  Data Key        │
   └──────────────────┘

   DECRYPTION FLOW:
   Encrypted Data Key ──► KMS (decrypt with CMK) ──► Plaintext Data Key ──► Decrypt Data
```

**Why Envelope Encryption?**
- CMK never leaves KMS (FIPS 140-2 validated)
- Data keys handle bulk encryption (fast, efficient)
- Only the encrypted data key is stored with data

---

### Q: Types of CMKs in AWS KMS

| Type | Managed By | Rotation | Use Case |
|---|---|---|---|
| **AWS Managed** | AWS | Auto (every year) | Default for AWS services (`aws/s3`, `aws/ebs`) |
| **Customer Managed** | Customer | Configurable | Full control: custom policies, cross-account |
| **Custom Key Store** | Customer (CloudHSM) | Customer controlled | Regulatory compliance requiring dedicated HSM |

---

### Q: KMS Key Policy vs IAM Policy

| Feature | KMS Key Policy | IAM Policy |
|---|---|---|
| **Attached To** | The KMS key itself | IAM user/role/group |
| **Required?** | ✅ Yes (every key MUST have one) | Optional |
| **Cross-Account** | Must explicitly allow | Not sufficient alone |

> 💡 For cross-account KMS access: need **BOTH** key policy (on key) AND IAM policy (on principal).

---

### Q: KMS Boto3 Python Example

```python
import boto3

kms = boto3.client('kms', region_name='us-east-1')

# --- Generate Data Key (Envelope Encryption) ---
response = kms.generate_data_key(
    KeyId='alias/my-cmk',
    KeySpec='AES_256'
)
plaintext_key = response['Plaintext']       # Use to encrypt data
encrypted_key = response['CiphertextBlob']  # Store alongside encrypted data

# --- Encrypt directly (small data < 4KB) ---
enc_response = kms.encrypt(
    KeyId='alias/my-cmk',
    Plaintext=b'Sensitive Data'
)
ciphertext = enc_response['CiphertextBlob']

# --- Decrypt ---
dec_response = kms.decrypt(CiphertextBlob=ciphertext)
plaintext = dec_response['Plaintext']  # b'Sensitive Data'
```

---

## 2.4 🟡 VPC Security (Security Groups & NACLs)

### Q: What is AWS VPC?

**VPC** (Virtual Private Cloud) is your logically isolated virtual network in AWS.

| Component | Description |
|---|---|
| **VPC** | Your private network in the cloud |
| **Subnets** | Segments within VPC (public/private) |
| **Route Tables** | Rules for directing network traffic |
| **Internet Gateway** | Enables internet access for public subnets |
| **NAT Gateway** | Allows private subnet outbound internet access |
| **VPC Peering** | Connects two VPCs privately |
| **Transit Gateway** | Hub for connecting multiple VPCs and on-prem |

---

### Q: Security Groups vs NACLs — The Most Asked Question!

| Feature | Security Group | NACL (Network ACL) |
|---|---|---|
| **Level** | 🖥️ Instance/ENI level | 🌐 Subnet level |
| **Statefulness** | ✅ Stateful (return traffic auto-allowed) | ❌ Stateless (must allow both directions) |
| **Rules** | Allow rules ONLY | Both Allow & Deny rules |
| **Rule Evaluation** | ALL rules evaluated together | Rules evaluated in NUMBER order (lowest first) |
| **Default Behavior** | Deny all inbound, Allow all outbound | Default NACL: Allow all; Custom NACL: Deny all |
| **Use Case** | Fine-grained instance-level control | Subnet-wide IP range blocking |

```
Internet ──► [NACL] ──► Subnet ──► [Security Group] ──► EC2 Instance
              Layer 1                    Layer 2

              DEFENSE IN DEPTH: Use BOTH together!
```

> 💡 **Interview Tip:** "Security Groups are instance-level **stateful** firewalls, NACLs are subnet-level **stateless** firewalls."

---

### Q: What are VPC Endpoints?

| Type | Mechanism | Supported Services | Cost |
|---|---|---|---|
| **Gateway Endpoint** | Route table entry | S3, DynamoDB | Free |
| **Interface Endpoint** | ENI with private IP (PrivateLink) | 100+ services (KMS, SQS, SNS) | Hourly + data |

**Security Benefits:**
- Traffic stays within AWS backbone network
- No need for Internet Gateway, NAT, or VPN
- Can apply endpoint policies for granular access control

---

### Q: What is VPC Flow Logs?

VPC Flow Logs capture IP traffic information for network interfaces in your VPC.

```
Flow Log Record Example:
2 123456789012 eni-abc123 10.0.1.5 52.94.76.5 49152 443 6 20 4000 1620140661 1620140721 ACCEPT OK

Fields: version | account-id | interface-id | srcaddr | dstaddr |
        srcport | dstport | protocol | packets | bytes | start | end | action
```

**Use Cases:** Security analysis, troubleshooting, compliance auditing
**Destinations:** CloudWatch Logs, S3, Kinesis Data Firehose

---

## 2.5 🟡 AWS GuardDuty (Threat Detection)

### Q: What is Amazon GuardDuty?

GuardDuty is a **managed intelligent threat detection service** using ML, anomaly detection, and threat intelligence feeds.

| Data Source | What It Monitors |
|---|---|
| **CloudTrail Management Events** | Account-level API activity |
| **CloudTrail S3 Data Events** | S3 object-level operations |
| **VPC Flow Logs** | Network traffic patterns |
| **DNS Query Logs** | DNS resolution activity |
| **EKS Audit Logs** | Kubernetes API activity |
| **RDS Login Activity** | Database authentication attempts |
| **EBS Volumes** | Malware scanning |
| **Lambda Network Activity** | Serverless function network behavior |

---

### Common GuardDuty Findings

| Finding | Description | Severity |
|---|---|---|
| `UnauthorizedAccess:IAMUser/MaliciousIPCaller` | API call from known malicious IP | 🔴 High |
| `Recon:EC2/PortProbeUnprotectedPort` | Port scanning detected | 🟡 Medium |
| `CryptoCurrency:EC2/BitcoinTool.B!DNS` | Crypto mining DNS queries | 🔴 High |
| `Exfiltration:S3/ObjectRead.Unusual` | Unusual S3 data access | 🔴 High |
| `Trojan:EC2/DNSDataExfiltration` | DNS tunneling for data theft | 🔴 High |
| `UnauthorizedAccess:EC2/RDPBruteForce` | RDP brute force attack | 🟡 Medium |

---

### GuardDuty Integration Flow

```
GuardDuty Finding ──► EventBridge Rule ──► SNS (Alert Team)
                                       ──► Lambda (Auto-Remediate)
                                       ──► Security Hub (Aggregate)
                                       ──► SIEM (External Tool)
```

---

## 2.6 🟡 AWS Security Hub

### Q: What is AWS Security Hub?

Security Hub is a **centralized security posture management dashboard**.

```
┌──────────────────────────────────────────────────────────────────┐
│                    AWS SECURITY HUB                              │
│                                                                  │
│  INPUT SOURCES:                                                  │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌──────────────┐  │
│  │ GuardDuty  │ │ Inspector  │ │   Macie    │ │ AWS Config   │  │
│  └─────┬──────┘ └─────┬──────┘ └─────┬──────┘ └──────┬───────┘  │
│        │              │              │               │           │
│        ▼              ▼              ▼               ▼           │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │          AGGREGATED FINDINGS DASHBOARD                   │    │
│  │  • AWS Foundational Security Best Practices              │    │
│  │  • CIS AWS Foundations Benchmark v1.4 / v3.0             │    │
│  │  • PCI DSS v3.2.1                                        │    │
│  │  • NIST SP 800-53 Rev. 5                                 │    │
│  └──────────────────────────────────────────────────────────┘    │
│        │                                                         │
│        ▼  OUTPUTS:                                               │
│  ┌────────────┐ ┌────────────────────┐ ┌───────────────────┐    │
│  │ EventBridge│ │ Lambda Remediation │ │  Custom Actions   │    │
│  └────────────┘ └────────────────────┘ └───────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

---

## 2.7 🔴 AWS WAF & Shield

### Q: What is AWS WAF?

| Feature | Description |
|---|---|
| **SQL Injection Protection** | Detects and blocks malicious SQL queries |
| **XSS Protection** | Blocks cross-site scripting attacks |
| **Rate-Based Rules** | Throttle IPs exceeding request thresholds |
| **Geo-Matching** | Restrict/allow access by country |
| **IP Sets** | Whitelist/blacklist specific IP ranges |
| **Bot Control** | Managed rule group for bot detection |
| **Account Takeover Prevention** | Detect credential stuffing attacks |

> Integrates with: **CloudFront**, **ALB**, **API Gateway**, **AppSync**, **Cognito**

---

### Q: What is AWS Shield?

| Feature | Shield Standard (Free) | Shield Advanced (Paid) |
|---|---|---|
| **Protection** | Layer 3/4 DDoS | Layer 3/4/7 DDoS |
| **Availability** | Auto-enabled for all accounts | Subscription-based |
| **Response Team** | ❌ | ✅ 24/7 DDoS Response Team (DRT) |
| **Cost Protection** | ❌ | ✅ DDoS cost refund protection |
| **Visibility** | Basic | Advanced real-time metrics |
| **WAF Integration** | ❌ | ✅ Free WAF usage for protected resources |

---

## 2.8 🟡 AWS CloudTrail & Config

### Q: AWS CloudTrail — The Audit Log of AWS

| Feature | Details |
|---|---|
| **What it logs** | WHO did WHAT on WHICH resource, WHEN, and from WHERE |
| **Event Types** | Management Events, Data Events, Insight Events |
| **Storage** | S3 bucket (encrypted), optional CloudWatch Logs |
| **Integrity** | Log file validation (digest files for tamper detection) |
| **Multi-Region** | Aggregate logs across all regions |
| **Use Cases** | Security auditing, compliance, forensic investigation |

**CloudTrail Log Entry Example:**

```json
{
  "eventTime": "2026-04-11T10:15:30Z",
  "eventSource": "s3.amazonaws.com",
  "eventName": "PutBucketPolicy",
  "awsRegion": "us-east-1",
  "sourceIPAddress": "203.0.113.50",
  "userIdentity": {
    "type": "IAMUser",
    "userName": "john.doe",
    "arn": "arn:aws:iam::123456789012:user/john.doe"
  },
  "requestParameters": {
    "bucketName": "my-secure-bucket"
  }
}
```

---

### Q: AWS Config vs CloudTrail

| | CloudTrail | AWS Config |
|---|---|---|
| **Focus** | API Activity (who did what) | Resource Configuration (what changed) |
| **Key Question** | "Who deleted the S3 bucket?" | "Was the S3 bucket ever public?" |
| **Type** | Event logs | Configuration snapshots + history |
| **Remediation** | Manual investigation | Auto-remediation via SSM or Lambda |

> 💡 **Together:** CloudTrail + Config = complete audit picture (actions + state changes)

---

### AWS Config Rules Examples

| Rule | What It Checks |
|---|---|
| `s3-bucket-public-read-prohibited` | No public read access on S3 buckets |
| `encrypted-volumes` | All EBS volumes are encrypted |
| `iam-root-access-key-check` | Root account has no access keys |
| `mfa-enabled-for-iam-console-access` | MFA enabled for console users |
| `vpc-flow-logs-enabled` | VPC Flow Logs are active |

---

## 2.9 🔴 Data Protection in AWS

### Q: How do you secure data at rest and in transit?

| Protection | At Rest | In Transit |
|---|---|---|
| **Encryption** | KMS, SSE-S3, SSE-KMS, SSE-C, CloudHSM | TLS 1.2/1.3, SSL, ACM certificates |
| **Services** | S3, EBS, RDS encryption | ALB/NLB with HTTPS, VPN, Direct Connect |
| **Key Management** | AWS KMS, CloudHSM, Secrets Manager | Certificate Manager (ACM) |
| **Access Control** | Bucket policies, IAM, VPC Endpoints | Security Groups, NACLs |
| **Data Discovery** | Amazon Macie (PII/PHI detection) | VPC Flow Logs analysis |

---

### S3 Encryption Options

| Type | Key Management | Use Case |
|---|---|---|
| **SSE-S3** | AWS manages keys entirely | Simple default encryption |
| **SSE-KMS** | You control CMK in KMS | Audit key usage via CloudTrail |
| **SSE-C** | You provide encryption key | Full customer control |
| **Client-Side** | You encrypt before upload | Maximum control & compliance |

---

## 2.10 🔴 Incident Response in AWS

### Q: Walk through an AWS incident response scenario

```
SCENARIO: GuardDuty alerts — Compromised IAM Credentials
═══════════════════════════════════════════════════════════

Step 1: 🔍 DETECT
  ├─► GuardDuty: UnauthorizedAccess:IAMUser/MaliciousIPCaller
  ├─► Security Hub: Aggregates finding, assigns severity
  └─► EventBridge: Triggers SNS alert to security team

Step 2: 📊 ANALYZE
  ├─► CloudTrail: Review all API calls by compromised identity
  ├─► AWS Config: Check what resources were created/modified
  ├─► VPC Flow Logs: Identify data exfiltration attempts
  └─► Determine blast radius (affected accounts, resources, data)

Step 3: 🛑 CONTAIN
  ├─► IMMEDIATELY disable compromised IAM access keys
  ├─► Attach explicit DENY-ALL policy to user/role
  ├─► Isolate affected EC2 instances (restrictive Security Group)
  └─► Block malicious IPs via WAF/NACL

Step 4: 🧹 ERADICATE
  ├─► Rotate ALL credentials (not just compromised ones)
  ├─► Delete unauthorized resources (IAM users, roles, EC2, Lambda)
  ├─► Remove backdoors (unauthorized SSH keys, security groups)
  └─► Patch the original vulnerability

Step 5: 🔄 RECOVER
  ├─► Restore from known-good backups/AMIs
  ├─► Re-enable services with new credentials
  ├─► Verify integrity via Config compliance checks
  └─► Implement enhanced monitoring for 30 days

Step 6: 📝 LESSONS LEARNED
  ├─► Document complete timeline and actions
  ├─► Update detection rules and runbooks
  ├─► Implement preventive controls (SCPs, Permission Boundaries)
  └─► Conduct tabletop exercise based on incident
```

---

## 2.11 🔴 Compliance in AWS

### Q: AWS Services for Compliance

| Service | Compliance Role |
|---|---|
| **AWS Artifact** | Download AWS compliance reports (SOC 1/2/3, ISO, PCI, HIPAA) |
| **AWS Config** | Continuous compliance monitoring with 300+ managed rules |
| **AWS Audit Manager** | Automate evidence collection for audits |
| **Security Hub** | CIS, PCI DSS, NIST compliance dashboards |
| **CloudTrail** | Complete API audit trail |
| **Macie** | Discover and classify sensitive data (PII, PHI, financial) |
| **GuardDuty** | Continuous threat detection |
| **IAM Access Analyzer** | Validate resource policies for unintended access |
| **AWS Organizations + SCPs** | Enforce compliance guardrails across all accounts |

---

# PART 3 — SCENARIO-BASED QUESTIONS

---

### 🔴 Scenario 1: "An S3 bucket was accidentally made public. How do you respond?"

```
1. 🔍 DETECT    → Security Hub / Config rule alert: s3-bucket-public-read-prohibited
2. 🛑 BLOCK     → Apply bucket policy to DENY public access immediately
3. 📋 AUDIT     → CloudTrail: WHO changed the bucket policy? WHEN? FROM WHERE?
4. 🔎 VERIFY    → Macie scan: Was any sensitive data exposed?
5. 🔒 PREVENT   → Enable S3 Block Public Access at ACCOUNT level
6. ⚙️ AUTOMATE  → Config Rule + SSM Automation / Lambda auto-remediation
7. 📝 DOCUMENT  → Log incident, update S3 security baseline
```

---

### 🔴 Scenario 2: "Give a third-party SaaS secure access to your S3"

```
1. Create an IAM ROLE (never a user!) with minimum S3 permissions
2. Set up Trust Policy with SaaS provider's AWS account ID
3. Add External ID for "confused deputy" protection
4. Apply resource conditions (IP, MFA, time, encryption)
5. Set session duration limits (1 hour recommended)
6. Enable CloudTrail logging to monitor all third-party API calls
7. Regularly review and audit the cross-account access
```

---

### 🔴 Scenario 3: "Your EC2 instance is compromised. What do you do?"

```
1. 🛑 ISOLATE   → Change SG to deny ALL inbound/outbound traffic
2. 💾 PRESERVE  → Take EBS snapshot immediately (forensic evidence)
3. 🔍 ANALYZE   → VPC Flow Logs + CloudTrail + GuardDuty findings
4. 🔑 CONTAIN   → Revoke all IAM roles attached to the instance
5. 🗑️ TERMINATE → Destroy the compromised instance (never clean in-place)
6. 🏗️ REBUILD   → Launch new instance from known-good hardened AMI
7. 🔒 HARDEN    → Updated SGs, latest patches, enhanced monitoring
```

---

### 🔴 Scenario 4: "Enforce encryption across all AWS services"

```
1. 📦 S3       → Default encryption (SSE-KMS) + bucket policy denying unencrypted PutObject
2. 💽 EBS      → Enable account-level default EBS encryption
3. 🗄️ RDS      → Enable encryption at creation (⚠️ CANNOT add later!)
4. 🌐 Transit  → Enforce HTTPS everywhere (ALB + ACM certificates)
5. 📋 Audit    → AWS Config rules: encrypted-volumes, s3-bucket-ssl-requests-only
6. 🚫 Prevent  → SCP: Deny resource creation without encryption parameter
7. 📊 Monitor  → Security Hub compliance score dashboard
```

---

### 🔴 Scenario 5: "Design a secure multi-account AWS architecture"

```
┌─────────────────────────────────────────────────────────────┐
│                   AWS ORGANIZATIONS                         │
│                                                             │
│  Management Account (billing + SCPs only)                   │
│  │                                                          │
│  ├── Security OU                                            │
│  │   ├── Log Archive Account (CloudTrail, Config, S3)       │
│  │   └── Security Tooling Account (GuardDuty, Sec Hub)      │
│  │                                                          │
│  ├── Production OU (strict SCPs)                            │
│  │   ├── Prod-App Account                                   │
│  │   └── Prod-Data Account                                  │
│  │                                                          │
│  ├── Development OU (relaxed SCPs)                          │
│  │   ├── Dev Account                                        │
│  │   └── Staging Account                                    │
│  │                                                          │
│  └── Sandbox OU (most permissive, budget limits)            │
│      └── Sandbox Account                                    │
│                                                             │
│  SCPs enforce: encryption, region restrictions,             │
│  block root usage, require tags, deny public S3             │
└─────────────────────────────────────────────────────────────┘
```

---

# PART 4 — QUICK CHEAT SHEETS

---

## 🗺️ AWS Security Services Ecosystem Map

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    AWS SECURITY SERVICES ECOSYSTEM                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🔐 IDENTITY & ACCESS             │  🔍 DETECTION & MONITORING          │
│  ├─ IAM (Users/Roles/Policies)    │  ├─ GuardDuty (Threat Detection)   │
│  ├─ IAM Identity Center (SSO)     │  ├─ CloudTrail (API Audit Logs)    │
│  ├─ Cognito (App User Auth)       │  ├─ CloudWatch (Metrics & Alarms)  │
│  ├─ IAM Access Analyzer           │  ├─ VPC Flow Logs (Network)        │
│  ├─ AWS Organizations + SCPs      │  ├─ Security Hub (Central Dash)    │
│  └─ AWS Verified Access           │  ├─ Amazon Detective (Investigate) │
│                                   │  └─ Security Lake (Data Lake)      │
│                                   │                                     │
│  🔒 DATA PROTECTION               │  🌐 NETWORK SECURITY               │
│  ├─ KMS (Key Management)          │  ├─ Security Groups (Instance FW)  │
│  ├─ CloudHSM (Hardware Keys)      │  ├─ NACLs (Subnet FW)             │
│  ├─ Macie (Data Discovery)        │  ├─ AWS WAF (Web App Firewall)     │
│  ├─ ACM (TLS Certificates)        │  ├─ AWS Shield (DDoS Protection)   │
│  ├─ Secrets Manager               │  ├─ AWS Network Firewall           │
│  └─ S3 Object Lock (WORM)         │  ├─ VPC Endpoints (PrivateLink)    │
│                                   │  └─ Route 53 (DNS Security)        │
│                                   │                                     │
│  📋 COMPLIANCE & GOVERNANCE        │  🐛 VULNERABILITY MANAGEMENT       │
│  ├─ AWS Config (Resource Audit)   │  ├─ Amazon Inspector               │
│  ├─ Audit Manager                 │  ├─ AWS Trusted Advisor            │
│  ├─ AWS Artifact (Reports)        │  ├─ IAM Access Analyzer            │
│  ├─ AWS Organizations             │  └─ ECR Image Scanning             │
│  └─ Control Tower                 │                                     │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 🔑 Top 15 Golden Rules for AWS Security Interviews

```
 1.  Always START with the Shared Responsibility Model
 2.  IAM Least Privilege = Answer to 50% of security questions
 3.  Encryption at rest (KMS) + in transit (TLS) = ALWAYS
 4.  Security Groups = Stateful  |  NACLs = Stateless
 5.  GuardDuty = Threat Detection  |  Security Hub = Central Dashboard
 6.  CloudTrail = WHO did WHAT  |  Config = WHAT changed
 7.  Prefer IAM ROLES over Users for all non-human access
 8.  VPC Endpoints = Keep traffic PRIVATE within AWS
 9.  Defense in Depth = Layer multiple controls at every level
10.  Automate EVERYTHING (Lambda + EventBridge + Config Rules)
11.  SCPs = Account-level guardrails (preventive controls)
12.  Macie = Sensitive data discovery  |  Inspector = Vulnerability scanning
13.  Never use root account for daily operations
14.  Log everything: CloudTrail + VPC Flow Logs + DNS Logs
15.  Incident Response: Isolate FIRST, Investigate SECOND
```

---

## ⚡ Quick Comparison: Encryption Services

| Service | Purpose | Key Feature |
|---|---|---|
| **KMS** | Managed key management | Envelope encryption, audit via CloudTrail |
| **CloudHSM** | Hardware security module | FIPS 140-2 Level 3, dedicated hardware |
| **ACM** | TLS/SSL certificate management | Free public certs, auto-renewal |
| **Secrets Manager** | Store & rotate secrets | Auto-rotation for RDS, Redshift, DocumentDB |

---

## ⚡ Quick Comparison: Monitoring Services

| Service | Monitors | Output |
|---|---|---|
| **CloudTrail** | API calls (who did what) | Event logs in S3 |
| **CloudWatch** | Metrics, logs, alarms | Dashboards, alerts |
| **VPC Flow Logs** | Network traffic | Traffic records in S3/CW |
| **GuardDuty** | Threats (ML-based) | Security findings |
| **Config** | Resource configurations | Compliance reports |
| **Security Hub** | All of the above | Centralized dashboard |

---

## 🎯 Behavioral Questions — STAR Method

| Step | Framework | Example |
|---|---|---|
| **S** — Situation | Set the context | "Our monitoring detected unusual API calls at 2 AM" |
| **T** — Task | Your responsibility | "As on-call security engineer, I needed to assess and contain the threat" |
| **A** — Action | Steps you took | "I disabled the access keys, analyzed CloudTrail logs, isolated affected resources" |
| **R** — Result | Quantified outcome | "Contained within 45 minutes, zero data loss, MFA now prevents 100% of similar attacks" |

---

## 📊 Key Security Metrics to Know

| Metric | Description | Industry Benchmark |
|---|---|---|
| **MTTD** | Mean Time to Detect | < 200 days (IBM benchmark) |
| **MTTR** | Mean Time to Respond | < 70 days (IBM benchmark) |
| **Patch SLA** | Critical vuln patching | < 24 hours for critical |
| **MFA Coverage** | % of users with MFA | 100% target |
| **Security Score** | Security Hub score | > 80% target |

---

## 📚 Sources & References

- IGM Guru — Cybersecurity Interview Questions
- iCert Global — Top Cybersecurity Interview Questions 2026
- InterviewBaba — AWS Security Interview Questions
- CrawSec — AWS Security Interview Q&A
- DevOps Training Institute — Cloud Security Engineer Questions
- Modern Technologist — AWS IAM Interview Questions
- InterviewPrep — AWS KMS Questions
- ThinkCloudly — VPC Security Interview Questions
- DevOpsSchool — Top 50 AWS VPC Questions
- AWS Official Documentation — aws.amazon.com/security
- NIST SP 800-61 — Incident Response Guide
- MITRE ATT&CK Framework — attack.mitre.org
- OWASP Top 10 — owasp.org

---

> 💡 **Pro Tip:** Structure every interview answer as: **WHAT** it is → **WHY** it matters → **HOW** you implement it → **REAL-WORLD** example
>
> Use the **STAR method** (Situation, Task, Action, Result) for behavioral questions and always tie security back to business impact.

---

**Good luck with your interview! 🚀**
