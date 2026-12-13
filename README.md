# Hi, I'm Joseph Mwangi Muiruri 👋

**Backend, Cloud & DevOps Engineer** · Python · Django · AWS Certified Solutions Architect · Kubernetes  
📍 Nairobi, Kenya (`UTC+3` — full working-hours overlap with UK & Europe)  
🌍 Open to **EMEA / Global Remote** roles and **Europe / Australia** opportunities

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muiruri-joseph-a7190b60)
[![Email](https://img.shields.io/badge/Email-1f2937?style=flat-square&logo=gmail&logoColor=white)](mailto:joseph.m.muiruri094@gmail.com)

---

### What I Build
I design, containerize, and operate production web, automation, and AI systems end-to-end—bridging **Python/Django backend engineering** with **AWS cloud architecture, Kubernetes, CI/CD, and observability**.

---

## Featured Production Systems

### 1. RentFlow — Multi-Tenant Property Management & Governed AI Platform
🔗 **Live:** [telmacsolutions.co.ke](https://www.telmacsolutions.co.ke)  
**Stack:** `Python` · `Django` · `React` · `PostgreSQL` · `Model Context Protocol (MCP)` · `LLM APIs` · `Cron` · `M-Pesa C2B`

Built from real property-management operations with double-entry accounting integrity and production automation:
- **Automated SMS Reminders & API Auto-Receipting:** Cron-scheduled SMS arrears reminders plus API-driven M-Pesa C2B / KCB bank reconciliation that posts to double-entry tenant ledgers and dispatches SMS links to verifiable **PDF receipts** (**+35%** timely rent collection, **>70%** reduction in manual admin overhead).
- **Governed AI (MCP):** In-process Model Context Protocol server exposing operational and financial modules to a React web assistant and a zero-dependency `stdio` bridge for Claude Desktop.
- **Zero-Trust Multi-Tenancy & Anti-Hallucination:** Django ORM-level tenant isolation, short-lived HMAC actor tokens, live DB role re-verification, and a deterministic financial grounding engine that verifies monetary figures against live ledger snapshots before output.

<p align="center">
  <img src="assets/rentflow-architecture.jpg" alt="RentFlow System Architecture" width="820" />
</p>

<p align="center">
  <img src="assets/rentflow-dashboard.png" alt="RentFlow Dashboard" width="48%" />
  &nbsp;
  <img src="assets/rentflow-ai-assistant.png" alt="RentFlow Governed AI Assistant" width="48%" />
</p>

---

### 2. Ruiru Titans — Football Operations & Competition Platform
🔗 **Live:** [ruirutitans.com](https://www.ruirutitans.com)  
**Stack:** `Python` · `Django` · `React` · `PostgreSQL` · `Docker` · `Kubernetes (k3s)` · `Traefik` · `GitHub Actions` · `GHCR`

Cloud-native community football platform supporting 40–50 active players with automated league tables, Golden Boot/assists/weekly MVP leaderboards, category-based team generation, and an interactive tactical pitch.
- **CI/CD & Container Operations:** Automated builds via **GitHub Actions** pushed to **GHCR**, deployed on a Linux VPS running **Kubernetes (`k3s`)**, **Traefik** (HTTPS ingress), and persistent volumes.

<p align="center">
  <img src="assets/ruirutitans-architecture.jpg" alt="Ruiru Titans Cloud-Native Deployment Architecture" width="820" />
</p>

<p align="center">
  <img src="assets/ruirutitans-home.png" alt="Ruiru Titans Club Portal" width="48%" />
  &nbsp;
  <img src="assets/ruirutitans-table.png" alt="Ruiru Titans Live League Standings" width="48%" />
</p>

---

## AWS Cloud, IaC & Observability Highlights
- **High Availability & Auto Scaling:** Reusable AMIs, Launch Templates, Application Load Balancer (ALB), and Multi-AZ Auto Scaling Groups in private subnets triggered by CloudWatch CPU alarms, validated under load testing.
- **Infrastructure as Code & Multi-AZ RDS:** Segmented VPCs (public/private subnets, Internet Gateway, route tables, least-privilege Security Groups) provisioned via **Terraform** and **AWS CloudFormation**, integrated with **Multi-AZ Amazon RDS MySQL** for automatic failover.
- **Observability & Alerting:** Real-time **AWS CloudWatch** dashboards and CPU threshold alarms wired to **Amazon SNS**, alongside **Prometheus** and **Grafana** for metrics and monitoring.

---

## Core Stack & Certifications

| Area | Technologies |
| :--- | :--- |
| **Backend & Web** | Python, Django, Django REST Framework, React, REST APIs, Multi-Tenant Architecture |
| **Cloud (AWS) & IaC** | EC2, RDS (Multi-AZ), S3, Lambda, ECS, EKS, VPC, ALB, ASG, Terraform, CloudFormation, SNS, IAM |
| **DevOps & Infra** | Docker, Kubernetes (`k3s`), GitHub Actions, GHCR, Traefik, Linux, Windows |
| **Observability** | Prometheus, Grafana, AWS CloudWatch |
| **Databases & AI** | PostgreSQL, MySQL, MongoDB, Model Context Protocol (MCP), LLM APIs |

**Certifications:**
- **AWS Certified Solutions Architect – Associate** (2025)
- **AWS Certified Cloud Practitioner** (2025)
- **Agentic AI: POC to Production on AWS** — BeSA (2026)
- **Introduction to Kubernetes (LFS158)** — The Linux Foundation (2025)
- **Huawei Certified Network Associate (HCNA)** (2019)
