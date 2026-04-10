# 🗺️ AWS Solutions Architect – Associate (SAA-C03) | Complete Roadmap & Study Guide

> **A comprehensive, week-by-week certification roadmap covering all 4 exam domains, key AWS services, study resources, and pro tips to pass the SAA-C03 exam.**

![AWS Badge](https://img.shields.io/badge/AWS-Solutions_Architect_Associate-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Exam Code](https://img.shields.io/badge/Exam-SAA--C03-232F3E?style=for-the-badge)
![Duration](https://img.shields.io/badge/Study_Plan-8_Weeks-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

---

## 📑 Table of Contents

- [Exam Overview](#-exam-overview)
- [Exam Domains & Weights](#-exam-domains--weights)
- [Domain 1: Design Secure Architectures (30%)](#-domain-1-design-secure-architectures-30)
- [Domain 2: Design Resilient Architectures (26%)](#-domain-2-design-resilient-architectures-26)
- [Domain 3: Design High-Performing Architectures (24%)](#-domain-3-design-high-performing-architectures-24)
- [Domain 4: Design Cost-Optimized Architectures (20%)](#-domain-4-design-cost-optimized-architectures-20)
- [8-Week Study Roadmap](#-8-week-study-roadmap)
- [Essential AWS Services Cheat Sheet](#-essential-aws-services-cheat-sheet)
- [Recommended Resources](#-recommended-resources)
- [Tips for Success](#-tips-for-success)
- [Roadmap Timeline Visual](#-roadmap-timeline-visual)
- [Sources](#-sources)

---

## 📋 Exam Overview

| Detail | Info |
| --- | --- |
| **Exam Code** | SAA-C03 |
| **Questions** | 65 (50 scored + 15 unscored) |
| **Duration** | 130 minutes |
| **Passing Score** | 720 / 1000 |
| **Format** | Multiple choice & multiple response |
| **Cost** | ~$150 USD |
| **Prerequisite** | 1+ year hands-on AWS experience (recommended, not required) |
| **Delivery** | Pearson VUE test center or online proctored |

---

## 📊 Exam Domains & Weights

| # | Domain | Weight |
| --- | --- | --- |
| 1 | **Design Secure Architectures** | **30%** |
| 2 | **Design Resilient Architectures** | **26%** |
| 3 | **Design High-Performing Architectures** | **24%** |
| 4 | **Design Cost-Optimized Architectures** | **20%** |

```text
📊 Domain Weight Distribution

Design Secure Architectures       ████████████████████████████████ 30%
Design Resilient Architectures    ██████████████████████████       26%
Design High-Performing Arch.      ████████████████████████         24%
Design Cost-Optimized Arch.       ████████████████████             20%
```

---

## 🔷 Domain 1: Design Secure Architectures (30%)

> ⚠️ **HIGHEST PRIORITY** — This is the most heavily weighted domain and the #1 reason candidates fail. Invest the most time here.

| Area | Services / Concepts |
| --- | --- |
| **IAM** | Users, Groups, Roles, Policies, Permission Boundaries, Policy Evaluation Logic, Cross-Account Access |
| **Identity Federation** | SAML 2.0, Web Identity Federation, AWS IAM Identity Center (SSO), Amazon Cognito |
| **VPC Security** | Security Groups vs. NACLs, VPC Endpoints (Gateway & Interface), AWS PrivateLink |
| **Network Security** | AWS WAF, AWS Shield (Standard & Advanced), AWS Network Firewall, Firewall Manager |
| **Data Protection** | AWS KMS (CMKs, key rotation), CloudHSM, ACM (certificates), S3 encryption (SSE-S3, SSE-KMS, SSE-C), SSL/TLS |
| **Monitoring & Compliance** | AWS CloudTrail, AWS Config, Amazon GuardDuty, Amazon Macie |
| **Core Principles** | Least Privilege, Shared Responsibility Model, Defense in Depth |

### 🔑 Key Concepts to Master

- **IAM Policy Evaluation Logic** — understand explicit deny, implicit deny, and allow
- **Encryption at Rest vs. In Transit** — know which services support which methods
- **Security Groups vs. NACLs** — stateful vs. stateless, allow/deny rules
- **VPC Endpoints** — Gateway (S3, DynamoDB) vs. Interface (everything else)

---

## 🔷 Domain 2: Design Resilient Architectures (26%)

| Area | Services / Concepts |
| --- | --- |
| **High Availability** | Multi-AZ deployments, Multi-Region strategies, Elastic Load Balancing (ALB, NLB, GWLB), Auto Scaling Groups |
| **Disaster Recovery** | Backup & Restore, Pilot Light, Warm Standby, Active-Active; RTO/RPO analysis |
| **Decoupling** | Amazon SQS, Amazon SNS, Amazon EventBridge, AWS Step Functions |
| **Serverless** | AWS Lambda, API Gateway, DynamoDB (Global Tables, DAX), S3 Event Triggers |
| **Storage Resilience** | EBS Snapshots, S3 Versioning & Cross-Region Replication, AWS Backup, RDS/Aurora Multi-AZ & Read Replicas |
| **Containers** | Amazon ECS, EKS, AWS Fargate (basics) |

### 🔑 Key Concepts to Master

- **DR Strategies** — know the cost vs. recovery time tradeoffs for each pattern
- **RTO vs. RPO** — Recovery Time Objective vs. Recovery Point Objective
- **Loose Coupling** — when to use SQS vs. SNS vs. EventBridge
- **Multi-AZ vs. Multi-Region** — understand when each is appropriate

---

## 🔷 Domain 3: Design High-Performing Architectures (24%)

| Area | Services / Concepts |
| --- | --- |
| **Compute** | EC2 Instance Types & Families, Placement Groups, Lambda, Elastic Beanstalk, ECS/EKS |
| **Storage Performance** | S3 performance optimization, EBS Volume Types (gp3, io2, st1, sc1), Instance Store, Amazon EFS, Amazon FSx |
| **Database** | RDS & Aurora (Read Replicas, Multi-AZ), DynamoDB (provisioned vs. on-demand, DAX), ElastiCache (Redis vs. Memcached), Redshift |
| **Networking** | CloudFront (CDN), Route 53 routing policies (Simple, Weighted, Latency, Failover, Geolocation), Global Accelerator, Direct Connect, VPN |
| **Caching** | ElastiCache, DAX, CloudFront |
| **Scalability** | Auto Scaling, ALB/NLB, Launch Templates, Lifecycle Hooks |

### 🔑 Key Concepts to Master

- **EBS Volume Types** — know IOPS and throughput characteristics for each type
- **S3 Performance** — multipart upload, S3 Transfer Acceleration, byte-range fetches
- **Route 53 Routing Policies** — understand all 6 policies and their use cases
- **Caching Strategy** — when to use CloudFront vs. ElastiCache vs. DAX

---

## 🔷 Domain 4: Design Cost-Optimized Architectures (20%)

| Area | Services / Concepts |
| --- | --- |
| **Pricing Models** | On-Demand, Reserved Instances, Spot Instances, Savings Plans, Dedicated Hosts |
| **Right-Sizing** | Compute Optimizer, proper instance selection, database sizing |
| **Storage Optimization** | S3 Storage Classes (Standard, IA, One Zone-IA, Glacier, Glacier Deep Archive, Intelligent-Tiering), Lifecycle Policies |
| **Cost Tools** | AWS Cost Explorer, AWS Budgets, AWS Trusted Advisor, Cost & Usage Reports |
| **Architectural Tradeoffs** | Serverless vs. always-on, Managed vs. self-managed, Multi-region vs. single-region |
| **Resource Management** | Tagging strategies, automated cleanup, scheduled scaling |

### 🔑 Key Concepts to Master

- **EC2 Pricing Models** — when to use Reserved vs. Spot vs. On-Demand vs. Savings Plans
- **S3 Storage Classes** — cost tiers and retrieval time for each class
- **Serverless Cost Benefits** — pay-per-use model advantages for variable workloads
- **Data Transfer Costs** — understand inter-region, inter-AZ, and internet egress pricing

---

## 📅 8-Week Study Roadmap

> ⏱ **Estimated Effort:** ~10–15 hours/week

---

### 📘 Week 1: Foundations & Assessment

```text
🎯 Focus: AWS Fundamentals & Exam Orientation
```

- [ ] Download and read the [official AWS SAA-C03 exam guide](https://docs.aws.amazon.com/pdfs/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.pdf)
- [ ] Take a diagnostic practice test to identify weak areas
- [ ] Study: AWS Global Infrastructure (Regions, AZs, Edge Locations)
- [ ] Study: AWS Well-Architected Framework (5 Pillars)
- [ ] Study: Shared Responsibility Model
- [ ] Set up an [AWS Free Tier](https://aws.amazon.com/free/) account for hands-on labs
- [ ] Enroll in a video course (Stephane Maarek or Adrian Cantrill recommended)

---

### 📘 Week 2: Compute & Storage

```text
🎯 Focus: EC2, S3, EBS, EFS — Core Building Blocks
```

- [ ] Deep dive: EC2 (instance types, pricing, AMIs, user data, metadata)
- [ ] Study: Auto Scaling Groups, Elastic Load Balancing (ALB, NLB)
- [ ] Study: S3 (storage classes, lifecycle, versioning, replication, encryption)
- [ ] Study: EBS (volume types, snapshots), EFS, Instance Store
- [ ] Study: Storage Gateway, Snow Family (basics)
- [ ] 🖥️ **Hands-on:** Launch EC2 instances, configure S3 buckets, attach EBS volumes
- [ ] 🧪 Practice: 30+ domain-specific questions

---

### 📘 Week 3: Networking & VPC

```text
🎯 Focus: VPC Deep Dive, DNS, Content Delivery
```

- [ ] Deep dive: VPC (subnets, route tables, Internet Gateway, NAT Gateway)
- [ ] Study: Security Groups vs. NACLs, VPC Peering, VPC Endpoints, Transit Gateway
- [ ] Study: Route 53 (all routing policies, DNS concepts, health checks)
- [ ] Study: CloudFront (distributions, origins, caching behavior)
- [ ] Study: Direct Connect, VPN, AWS PrivateLink, Global Accelerator
- [ ] 🖥️ **Hands-on:** Build a multi-tier VPC from scratch with public/private subnets
- [ ] 🧪 Practice: 30+ domain-specific questions

---

### 📘 Week 4: Security & Identity ⚠️

```text
🎯 Focus: IAM, Encryption, Monitoring — 30% of the Exam!
```

- [ ] Deep dive: IAM (users, groups, roles, policies, permission boundaries)
- [ ] Study: Identity Federation (SAML, Cognito, IAM Identity Center)
- [ ] Study: KMS (CMKs, key rotation, grants), CloudHSM, ACM
- [ ] Study: Encryption at rest & in transit across all services
- [ ] Study: WAF, Shield, GuardDuty, Macie, Inspector
- [ ] Study: AWS Config, CloudTrail, Security Hub
- [ ] 🖥️ **Hands-on:** Create IAM policies with least privilege, enable MFA, configure KMS keys
- [ ] 🧪 Practice: 50+ security domain questions (this is 30% of the exam!)

---

### 📘 Week 5: Databases

```text
🎯 Focus: RDS, Aurora, DynamoDB, Caching Strategies
```

- [ ] Study: RDS (Multi-AZ, Read Replicas, encryption, automated backups, restore)
- [ ] Study: Aurora (serverless v2, global databases, replicas, cloning)
- [ ] Study: DynamoDB (partition keys, sort keys, Global Tables, DAX, streams, on-demand vs provisioned)
- [ ] Study: ElastiCache (Redis vs. Memcached — know the differences!)
- [ ] Study: Redshift, DocumentDB, Neptune, QLDB (basics)
- [ ] 🖥️ **Hands-on:** Deploy RDS Multi-AZ, create DynamoDB tables, configure ElastiCache
- [ ] 🧪 Practice: 30+ domain-specific questions

---

### 📘 Week 6: High Availability, Serverless & Application Integration

```text
🎯 Focus: DR Strategies, Lambda, Decoupling Patterns
```

- [ ] Study: DR strategies (Backup/Restore, Pilot Light, Warm Standby, Active-Active)
- [ ] Study: Lambda (event sources, concurrency, layers, destinations)
- [ ] Study: API Gateway (REST vs HTTP, throttling, caching, stages)
- [ ] Study: Step Functions, AppSync (basics)
- [ ] Study: SQS (Standard vs FIFO), SNS, EventBridge (decoupling patterns)
- [ ] Study: ECS, EKS, Fargate (task definitions, services, basics)
- [ ] Study: CloudWatch (metrics, alarms, logs, dashboards), CloudFormation, X-Ray
- [ ] 🖥️ **Hands-on:** Build a serverless API (Lambda + API Gateway + DynamoDB)
- [ ] 🧪 Practice: 30+ domain-specific questions

---

### 📘 Week 7: Cost Optimization & Mixed Review

```text
🎯 Focus: Pricing Models, Cost Tools, Full Practice Exams
```

- [ ] Study: EC2 pricing models (On-Demand, Reserved, Spot, Savings Plans, Dedicated)
- [ ] Study: S3 storage class optimization, lifecycle policies, Intelligent-Tiering
- [ ] Study: Cost Explorer, Budgets, Trusted Advisor, Compute Optimizer
- [ ] Study: Data transfer pricing, architectural tradeoffs for cost
- [ ] Study: AWS Organizations, Consolidated Billing, SCPs
- [ ] 🧪 Take **2 full-length practice exams** (65 questions each, timed at 130 min)
- [ ] 📝 Identify and deep-review all weak areas
- [ ] 📝 Create personal cheat sheets for each domain

---

### 📘 Week 8: Final Prep & Exam 🎯

```text
🎯 Focus: Final Review, Mock Exams, EXAM DAY
```

- [ ] Re-review the AWS Well-Architected Framework whitepaper
- [ ] Re-review the Disaster Recovery whitepaper
- [ ] Focus on your weakest domains with targeted practice questions
- [ ] 🧪 Take **1–2 more full-length mock exams** under strict timed conditions
- [ ] Final review of key services cheat sheets
- [ ] Review all flagged/bookmarked wrong answers from previous practice tests
- [ ] Rest and mental preparation (day before exam)
- [ ] **🎉 TAKE THE EXAM ✅**

---

## 🛠️ Essential AWS Services Cheat Sheet

| Category | Must-Know Services |
| --- | --- |
| **Compute** | EC2, Lambda, ECS, EKS, Fargate, Elastic Beanstalk |
| **Storage** | S3, EBS, EFS, FSx, Storage Gateway, Snow Family, AWS Backup |
| **Database** | RDS, Aurora, DynamoDB, ElastiCache, Redshift, DocumentDB |
| **Networking** | VPC, CloudFront, Route 53, Direct Connect, Global Accelerator, Transit Gateway, PrivateLink |
| **Security** | IAM, KMS, CloudHSM, WAF, Shield, GuardDuty, Macie, Inspector, CloudTrail, Config, Security Hub |
| **Integration** | SQS, SNS, EventBridge, API Gateway, Step Functions, AppSync |
| **Monitoring** | CloudWatch, CloudTrail, AWS Config, X-Ray |
| **Cost** | Cost Explorer, Budgets, Trusted Advisor, Compute Optimizer, Savings Plans |
| **Migration** | DMS, Snow Family, AWS Migration Hub, Application Discovery Service |
| **Management** | CloudFormation, Systems Manager, Organizations, Control Tower |
| **Developer** | CodePipeline, CodeBuild, CodeDeploy (basics) |

---

## 📚 Recommended Resources

### 🎥 Video Courses

| Resource | Platform | Notes |
| --- | --- | --- |
| [Stephane Maarek's SAA-C03 Course](https://www.udemy.com/) | Udemy | ⭐ Top-rated, most popular |
| [Adrian Cantrill's SAA Course](https://learn.cantrill.io/) | cantrill.io | ⭐ Deep dives, excellent labs |
| [Neal Davis SAA Course](https://www.udemy.com/) | Udemy | Concise and well-structured |

### 🧪 Practice Exams

| Resource | Platform | Notes |
| --- | --- | --- |
| [Tutorial Dojo Practice Exams](https://tutorialsdojo.com/) | TutorialsDojo | ⭐ Closest to real exam |
| [Whizlabs Practice Tests](https://www.whizlabs.com/) | Whizlabs | Good variety of questions |
| [MeasureUp Practice Tests](https://www.measureup.com/) | MeasureUp | Premium quality |

### 📖 Official AWS Resources

| Resource | Type |
| --- | --- |
| [AWS Skill Builder](https://skillbuilder.aws/) | Free Training & Labs |
| [AWS Well-Architected Labs](https://wellarchitectedlabs.com/) | Hands-on Labs |
| [AWS Whitepapers](https://aws.amazon.com/whitepapers/) | Must-Read Documents |
| [AWS Free Tier](https://aws.amazon.com/free/) | Hands-on Practice |
| [Official SAA-C03 Exam Guide (PDF)](https://docs.aws.amazon.com/pdfs/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.pdf) | Exam Blueprint |
| [AWS FAQ Pages](https://aws.amazon.com/faqs/) | Quick Reference |

### 📄 Must-Read Whitepapers

| Whitepaper | Why It Matters |
| --- | --- |
| AWS Well-Architected Framework | Covers all 5 pillars — exam is based on this |
| Disaster Recovery of Workloads on AWS | DR strategies are heavily tested |
| AWS Security Best Practices | Supports the 30% Security domain |
| Architecting for the Cloud: Best Practices | Core architectural patterns |

---

## ✅ Tips for Success

| # | Tip | Details |
| --- | --- | --- |
| 🎯 | **Prioritize Domain 1** | Security is 30% of the exam — master it first |
| 🖥️ | **Hands-on Labs Are King** | Build real architectures in the AWS Console — theory alone won't pass you |
| 🧠 | **Think Like an Architect** | The exam tests *decision-making*, not memorization — always ask "Why this service?" |
| 🧪 | **Practice Exams Early** | Start practice tests by Week 5 — don't wait until the last week |
| 📖 | **Read the Whitepapers** | Well-Architected Framework & Disaster Recovery whitepapers are high-yield |
| 📅 | **Book Your Exam Date Early** | A fixed deadline creates accountability and discipline |
| 🔄 | **Review Every Wrong Answer** | Understand *why* the right answer is right and *why* yours was wrong |
| ⏱️ | **Time Management** | ~2 min/question on exam day — flag tough ones and come back |
| 🕐 | **Consistency > Intensity** | 1–2 hours daily beats 10-hour weekend cramming |
| 👥 | **Join Communities** | Reddit r/AWSCertifications, Discord, LinkedIn study groups accelerate learning |
| 📝 | **Take Your Own Notes** | Build personal summary sheets — the act of writing reinforces memory |
| 🔀 | **Understand "Why"** | Don't just memorize — understand *why* one architecture is better than another |

---

## 📈 Roadmap Timeline Visual

```text
Week:  1       2       3       4       5       6       7       8
       ├───────┤
       Foundations & Assessment
               ├───────┤
               Compute & Storage
                       ├───────┤
                       Networking & VPC
                               ├───────┤
                               Security & Identity ⚠️ (30%)
                                       ├───────┤
                                       Databases
                                               ├───────┤
                                               HA, Serverless & Integration
                                                       ├───────┤
                                                       Cost Optimization & Review
                                                               ├───────┤
                                                               Final Prep & EXAM ✅
```

```text
📊 Study Effort Distribution (Recommended)

Security & Identity    ████████████████████████████████████████  ~25% of study time
Networking & VPC       ██████████████████████████████            ~18% of study time
Compute & Storage      ██████████████████████████                ~16% of study time
Databases              ████████████████████████                  ~14% of study time
HA & Serverless        ██████████████████████                    ~12% of study time
Cost Optimization      ████████████████                          ~10% of study time
Foundations            ██████████                                ~5% of study time
```

---

## 🏢 BMS Internal Support

> If you're a BMS colleague, leverage these internal resources for your career development:

| Resource | Description |
| --- | --- |
| **MyGrowth@BMS Career Navigator** | AI-recommended career paths & courses |
| **eLearnings & Online Trainings** | BMS-curated learning content |
| **LinkedIn Learning** | BMS provides access for many certification-related courses |
| **Cybersecurity KB** | Internal cybersecurity resources |
| **IT Service Desk** | Support for accessing learning platforms |

---

## 📄 Sources

- [AWS Official SAA-C03 Exam Guide (PDF)](https://docs.aws.amazon.com/pdfs/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.pdf)
- [Preporato - SAA-C03 Domain Breakdown 2026](https://preporato.com/certifications/amazon/solutions-architect-associate/articles/aws-saa-c03-exam-domains-complete-breakdown-2026)
- [DEV.to - SAA-C03 Syllabus & Study Guide 2025](https://dev.to/skillboosttrainer/aws-solutions-architect-syllabus-saa-c03-exam-domains-topics-study-guide-2025-update-3ih7)
- [DEV.to - Complete Study Guide for SAA-C03](https://dev.to/franciscojeg78/complete-study-guide-for-aws-certified-solutions-architect-associate-saa-c03-2c6n)
- [AWS Learning Zone - Complete Roadmap 2026](https://awslearningzone.com/complete-roadmap-to-become-an-aws-certified-solutions-architect-associate-in-2026/)
- [StudyTech - 6-Week SAA-C03 Guide](https://studytech.ai/blog/how-to-pass-aws-solutions-architect-associate-6-weeks)
- [CertStud - 30-Day SAA-C03 Plan](https://certstud.com/blog/aws-solutions-architect-study-plan-30-day-roadmap-2025)

---

## 📝 License

This study guide is for personal and educational use. AWS, Amazon Web Services, and all related logos are trademarks of Amazon.com, Inc.

---

> **⭐ If you found this helpful, star this repo and share it with your study group!**
>
> **Good luck on your SAA-C03 exam! 🚀**
