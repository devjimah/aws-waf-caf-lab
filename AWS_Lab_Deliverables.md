# Design and Evaluate an AWS Solution Using the Well-Architected and Cloud Adoption Frameworks

**Author:** Abraham Jimah Zorwi  
**Date:** February 11, 2026

---

## Task 1 – Review the Existing Architecture

### Current Workload Components

| Component                        | Description                                                                                   |
| -------------------------------- | --------------------------------------------------------------------------------------------- |
| **Frontend (Web Tier)**          | Web application serving HTML/CSS/JS to users, currently hosted on a single on-premises server |
| **Backend Database (Data Tier)** | Relational database storing application data, hosted on a separate on-premises server         |
| **Networking**                   | Static IP addressing and basic firewall configuration between the two tiers                   |
| **Storage**                      | Local disk storage attached to each server for application files and database volumes         |
| **User Access**                  | Users connect over the public internet to the frontend server's IP address                    |

### Identified Risks and Weaknesses

| #   | Risk / Weakness                               | Impact                                                                              |
| --- | --------------------------------------------- | ----------------------------------------------------------------------------------- |
| 1   | **Single-AZ / Single-Server Deployment**      | No fault tolerance — a single hardware failure takes the entire application offline |
| 2   | **No Automated Backup Strategy**              | Data loss risk — no regular, automated database or application-state backups        |
| 3   | **Open or Overly Permissive Security Groups** | Attack surface is wider than necessary; potential unauthorized access               |
| 4   | **No Auto-Scaling**                           | Cannot handle traffic spikes, leading to performance degradation or downtime        |
| 5   | **No Monitoring or Alerting**                 | Operational issues go undetected until users report them                            |
| 6   | **Manual Deployments**                        | Error-prone releases, no rollback capability, time-consuming change management      |
| 7   | **No Encryption at Rest or in Transit**       | Sensitive data could be exposed during transfer or from stolen media                |
| 8   | **No Disaster Recovery Plan**                 | Extended downtime in the event of a major incident; no RTO/RPO defined              |

---

## Task 2 – AWS Well-Architected Framework Assessment

### WAF Five-Pillar Evaluation Table

| Pillar                     | Observation                                                                                                                                                                           | Improvement Recommendation                                                                                                                                                                                                  | Supporting AWS Service                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Operational Excellence** | **Strength:** The two-tier architecture is simple and well-understood, making it easy to reason about operationally.                                                                  | Implement Infrastructure as Code (IaC) and CI/CD pipelines to automate deployments, enable runbook-driven operations, and make frequent, small, reversible changes.                                                         | **AWS CloudFormation** / **AWS CDK** for IaC; **AWS CodePipeline** + **CodeDeploy** for CI/CD             |
|                            | **Weakness:** All deployments, patching, and configuration changes are performed manually with no version control or rollback capability.                                             | Set up comprehensive observability with centralized logging, metrics dashboards, and automated alerting to anticipate problems before they impact users.                                                                    | **Amazon CloudWatch** (Logs, Metrics, Alarms, Dashboards)                                                 |
| **Security**               | **Strength:** The existing architecture already separates the web tier from the database tier, establishing a basic form of network segmentation.                                     | Enforce the principle of least privilege by tightening security groups (allow only necessary ports/IPs), placing the database in a private subnet with no public access, and using IAM roles instead of static credentials. | **AWS IAM** (Roles & Policies); **Amazon VPC** (Private Subnets, NACLs, Security Groups)                  |
|                            | **Weakness:** Security groups are overly permissive, no data encryption is in place (at rest or in transit), and there is no identity-based access management for the infrastructure. | Enable encryption at rest for all data stores and enforce TLS for all data in transit. Implement centralized threat detection and security monitoring.                                                                      | **AWS KMS** (encryption keys); **AWS Certificate Manager** (TLS); **Amazon GuardDuty** (threat detection) |
| **Reliability**            | **Strength:** The two-tier separation means the frontend and backend can be independently restarted without a monolithic failure cascade.                                             | Deploy across multiple Availability Zones with auto-scaling for the web tier and a Multi-AZ RDS deployment for the database to eliminate single points of failure.                                                          | **Elastic Load Balancing (ALB)**; **Amazon EC2 Auto Scaling**; **Amazon RDS Multi-AZ**                    |
|                            | **Weakness:** Single-server, single-AZ deployment means any hardware, network, or AZ-level failure takes the entire application offline. No backups are automated.                    | Automate database backups with point-in-time recovery and create a disaster recovery plan with defined RTO/RPO objectives.                                                                                                  | **Amazon RDS Automated Backups & Snapshots**; **AWS Backup**                                              |
| **Performance Efficiency** | **Strength:** A two-tier web + database architecture is a proven pattern that is straightforward to scale on AWS using managed services.                                              | Introduce caching layers to reduce database load and accelerate page delivery. Right-size EC2 instances using performance data, and use a CDN for static assets.                                                            | **Amazon ElastiCache** (Redis/Memcached); **Amazon CloudFront** (CDN); **AWS Compute Optimizer**          |
|                            | **Weakness:** Fixed on-premises hardware means the system cannot scale up or down based on actual demand, leading to either over-provisioning or resource starvation.                 | Use managed and serverless services where possible (e.g., RDS instead of self-managed DB) to offload undifferentiated heavy lifting and benefit from AWS-optimized infrastructure.                                          | **Amazon RDS**; **AWS Lambda** (for async tasks); **Amazon S3** (static hosting)                          |
| **Cost Optimization**      | **Strength:** The current two-tier model is lean — there are no unnecessary components, making it a good starting point for cost-efficient cloud mapping.                             | Use Reserved Instances or Savings Plans for predictable baseline workloads to reduce compute cost by up to 72%. Use Spot Instances for fault-tolerant batch or test workloads.                                              | **AWS Savings Plans**; **Reserved Instances**; **EC2 Spot Instances**                                     |
|                            | **Weakness:** With on-premises hardware, costs are fixed regardless of actual usage — there is no ability to scale down during low-demand periods.                                    | Implement cost monitoring, budgets, and alerts. Use auto-scaling to match capacity to demand so you only pay for what you use. Tag all resources for cost allocation and accountability.                                    | **AWS Cost Explorer**; **AWS Budgets**; **AWS Cost & Usage Report**; **Resource Tagging**                 |

---

## Task 3 – AWS Cloud Adoption Framework (CAF) Readiness Summary

### 1. Business Perspective

The Business perspective ensures that cloud investments align with the organization's strategic goals and deliver measurable value. Currently, the motivation for migrating the two-tier web application is to improve availability, scalability, and operational agility — all directly aligned with competitive business objectives. However, a formal cloud business case has not yet been developed. The organization should quantify the total cost of ownership (TCO) of the current on-premises infrastructure versus projected AWS costs using the **AWS Pricing Calculator** and **Migration Evaluator**. KPIs such as uptime improvement, time-to-market acceleration, and cost-per-transaction should be established before migration. A clear executive sponsor should be designated to champion the initiative, and a benefits realization plan should be created to track ROI post-migration. Without these, the migration risks lacking strategic direction and measurable success criteria.

### 2. People Perspective

The People perspective focuses on the skills, roles, and organizational culture needed to operate effectively in the cloud. Most of the current IT team has deep on-premises expertise but limited hands-on experience with AWS services, IaC tools, or DevOps practices. This skills gap is a critical barrier. A structured upskilling program should be implemented through **AWS Training and Certification** pathways — specifically targeting AWS Solutions Architect and SysOps Administrator certifications. Cloud roles such as Cloud Architect, Cloud Security Engineer, and DevOps Engineer should be defined and staffed (or mapped to existing roles). Additionally, a culture of experimentation and continuous improvement should be fostered, encouraging the team to adopt agile methodologies and blameless post-incident reviews. Change management efforts — including workshops, lunch-and-learns, and sandbox environments — will reduce resistance and build confidence across the organization.

### 3. Governance Perspective

The Governance perspective ensures that cloud activities are managed in alignment with organizational policies, compliance requirements, and risk management standards. Currently, governance around IT is largely informal — there are no codified change management processes, budget controls for cloud spend, or compliance frameworks governing data handling in the cloud. Key actions include: establishing a **Cloud Center of Excellence (CCoE)** or governance board to define and enforce policies; implementing **AWS Organizations** with Service Control Policies (SCPs) to create guardrails across accounts; deploying **AWS Config** rules for continuous compliance monitoring; and defining tagging standards for cost allocation and resource ownership. License management should be audited using **AWS License Manager**, and risk management processes should be updated to include cloud-specific threat models. Without strong governance, the organization risks uncontrolled spending, non-compliance, and operational chaos.

### 4. Platform Perspective

The Platform perspective focuses on building a scalable, secure, and well-architected cloud environment. The organization currently lacks a landing zone — a standardized, multi-account AWS environment structure. The first step should be deploying **AWS Control Tower** to create a well-governed landing zone with built-in guardrails. Networking should be designed using **Amazon VPC** with proper subnet segmentation (public/private), route tables, and VPC peering or Transit Gateway for future growth. A CI/CD pipeline should be established using **AWS CodePipeline**, **CodeBuild**, and **CodeDeploy** to automate application deployments. Infrastructure should be managed as code using **AWS CloudFormation** or the **AWS CDK**. Container orchestration via **Amazon ECS/EKS** or serverless compute via **AWS Lambda** should be evaluated for future workloads. The platform must be designed with extensibility in mind to support additional workloads beyond the initial two-tier application.

### 5. Security Perspective

The Security perspective ensures that the organization achieves its security, risk, and compliance objectives in the cloud. The current posture has significant gaps: no encryption, overly permissive firewall rules, no centralized identity management, and no security monitoring. Immediate priorities include: implementing **AWS IAM** with least-privilege policies and multi-factor authentication (MFA) for all human users; encrypting all data at rest using **AWS KMS** and in transit via TLS certificates from **AWS Certificate Manager**; enabling **Amazon GuardDuty** for continuous threat detection and **AWS CloudTrail** for API-level auditing; and using **AWS Security Hub** to aggregate findings across services. **AWS WAF** should be placed in front of the ALB to protect against common web exploits. A shared responsibility model awareness program should be conducted so all stakeholders understand what AWS secures and what the organization must secure.

### 6. Operations Perspective

The Operations perspective ensures the organization can run, use, and optimize cloud workloads effectively. Currently, operations are reactive — issues are discovered when users complain, and there are no runbooks or incident management processes. The organization should establish a comprehensive observability stack using **Amazon CloudWatch** for metrics, alarms, logs, and dashboards. **AWS Systems Manager** should be adopted for patch management, session management, and operational runbooks via Automation documents. An incident management workflow should be formalized, including automated escalation with **Amazon SNS** and integration with third-party tools like PagerDuty. Post-incident reviews should follow a blameless culture, and findings should feed back into system improvements. Health checks and synthetic monitoring via **Amazon CloudWatch Synthetics** should be implemented to proactively detect issues before users are impacted. The goal is to shift from reactive firefighting to proactive, automated operations.

---

## Task 4 – Improved Architecture Design

### Architecture Description

The revised architecture transforms the single-point-of-failure, two-tier on-premises system into a highly available, secure, and cost-optimized AWS deployment that addresses all five WAF pillars.

```
                          ┌──────────────────────────┐
                          │      Amazon Route 53     │
                          │    (DNS + Health Checks)  │
                          └────────────┬─────────────┘
                                       │
                          ┌────────────▼─────────────┐
                          │     Amazon CloudFront     │
                          │    (CDN + AWS WAF)        │
                          └────────────┬─────────────┘
                                       │
                 ┌─────────────────────────────────────────────┐
                 │               AWS VPC (10.0.0.0/16)         │
                 │                                             │
                 │  ┌──────────── Public Subnets ────────────┐ │
                 │  │                                        │ │
                 │  │  ┌──────────────────────────────────┐  │ │
                 │  │  │   Application Load Balancer      │  │ │
                 │  │  │        (Multi-AZ)                │  │ │
                 │  │  └───────┬──────────────┬───────────┘  │ │
                 │  │          │              │              │ │
                 │  └──────────│──────────────│──────────────┘ │
                 │             │              │                │
                 │  ┌──────────│─ Private Subnets (App) ──│──┐ │
                 │  │          │              │              │ │
                 │  │   ┌──────▼─────┐ ┌─────▼──────┐      │ │
                 │  │   │  EC2 (AZ-a)│ │ EC2 (AZ-b) │      │ │
                 │  │   │  (Auto     │ │ (Auto      │      │ │
                 │  │   │  Scaling   │ │  Scaling   │      │ │
                 │  │   │  Group)    │ │  Group)    │      │ │
                 │  │   └──────┬─────┘ └─────┬──────┘      │ │
                 │  │          │              │              │ │
                 │  └──────────│──────────────│──────────────┘ │
                 │             │              │                │
                 │  ┌──────────│─ Private Subnets (DB) ───│──┐ │
                 │  │          │              │              │ │
                 │  │   ┌──────▼─────┐ ┌─────▼──────┐      │ │
                 │  │   │ RDS Primary│ │ RDS Standby│      │ │
                 │  │   │  (AZ-a)   │ │  (AZ-b)    │      │ │
                 │  │   │           │ │ (Multi-AZ)  │      │ │
                 │  │   └───────────┘ └─────────────┘      │ │
                 │  │                                       │ │
                 │  └───────────────────────────────────────┘ │
                 │                                             │
                 │  ┌─── Shared Services ───────────────────┐ │
                 │  │  ElastiCache (Redis) · CloudWatch     │ │
                 │  │  NAT Gateway · S3 (Backups/Static)    │ │
                 │  └───────────────────────────────────────┘ │
                 └─────────────────────────────────────────────┘

    Supporting Services:   AWS KMS │ IAM │ CloudTrail │ GuardDuty
                           AWS Config │ CodePipeline │ AWS Backup
```

### Architectural Decisions Mapped to WAF Pillars

| WAF Pillar                 | How the New Architecture Addresses It                                                                                                                                                            |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Operational Excellence** | CloudFormation/CDK for IaC; CodePipeline for CI/CD; CloudWatch for full observability; Systems Manager for automated runbooks and patching.                                                      |
| **Security**               | VPC with public/private subnets; ALB + WAF for edge protection; KMS encryption at rest; ACM TLS certificates in transit; IAM least-privilege; GuardDuty + CloudTrail for detection & audit.      |
| **Reliability**            | Multi-AZ ALB + Auto Scaling Group for the web tier; Multi-AZ RDS with automated backups and point-in-time recovery; Route 53 health checks for DNS failover; AWS Backup for scheduled snapshots. |
| **Performance Efficiency** | CloudFront CDN for low-latency static delivery; ElastiCache Redis for database query caching; Auto Scaling to match capacity to demand; Compute Optimizer for right-sizing.                      |
| **Cost Optimization**      | Auto Scaling eliminates over-provisioning; Savings Plans / Reserved Instances for baseline; S3 for cost-effective static asset and backup storage; Cost Explorer + Budgets for visibility.       |

### Key Components Summary

| Component               | AWS Service                        | Purpose                                                |
| ----------------------- | ---------------------------------- | ------------------------------------------------------ |
| DNS & Routing           | Amazon Route 53                    | Domain management, health-check-based failover         |
| CDN & Edge Security     | Amazon CloudFront + AWS WAF        | Low-latency delivery, DDoS mitigation, OWASP rule sets |
| Load Balancing          | Application Load Balancer (ALB)    | Distribute traffic across AZs, SSL termination         |
| Web / App Tier          | Amazon EC2 + Auto Scaling Group    | Elastic compute, multi-AZ redundancy                   |
| Database Tier           | Amazon RDS (Multi-AZ)              | Managed relational DB, automated backups, failover     |
| Caching                 | Amazon ElastiCache (Redis)         | Reduce DB load, sub-millisecond reads                  |
| Static Assets & Backups | Amazon S3                          | Durable object storage with lifecycle policies         |
| Encryption              | AWS KMS + ACM                      | Key management, TLS certificates                       |
| Monitoring              | Amazon CloudWatch                  | Metrics, logs, alarms, dashboards                      |
| Security & Compliance   | IAM, GuardDuty, CloudTrail, Config | Access control, threat detection, auditing, compliance |
| CI/CD                   | AWS CodePipeline + CodeDeploy      | Automated, repeatable deployments                      |
| IaC                     | AWS CloudFormation / CDK           | Version-controlled infrastructure                      |

---

## Reflection

This lab deepened my understanding of how the **AWS Well-Architected Framework** and **Cloud Adoption Framework** work together to guide a cloud migration beyond simply "lifting and shifting" servers. Evaluating each WAF pillar forced me to look at the same architecture through five different lenses — security, reliability, cost, performance, and operational maturity — revealing weaknesses that a surface-level review would overlook, such as the absence of encryption, monitoring, and disaster recovery. The CAF exercise was equally valuable because it highlighted that successful cloud adoption is not just a technical challenge; it requires organizational readiness across business strategy, people skills, governance, and operations. The most important takeaway is that a well-architected cloud solution must be intentionally designed — it doesn't happen by default. Frameworks like WAF and CAF provide the structured thinking necessary to build resilient, secure, and cost-effective systems from day one.

---

_End of Lab Submission_
