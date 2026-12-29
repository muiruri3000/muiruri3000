# Hi, I'm Joseph Mwangi Muiruri 👋

**Backend, Cloud & DevOps Engineer** · Python · Django · AWS Certified Solutions Architect · Kubernetes  
📍 Nairobi, Kenya (`UTC+3` — full working-hours overlap with UK & Europe)  
🌍 Open to **EMEA / Global Remote** roles and **Europe / Australia** opportunities

[![Portfolio](https://img.shields.io/badge/Portfolio-muiruri.top-1e3a8a?style=flat-square&logo=googlechrome&logoColor=white)](https://muiruri.top/)
[![Articles](https://img.shields.io/badge/Articles-muiruri.top%2Farticles-0f766e?style=flat-square&logo=readthedocs&logoColor=white)](https://muiruri.top/articles/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muiruri-joseph-a7190b60)
[![Email](https://img.shields.io/badge/Email-1f2937?style=flat-square&logo=gmail&logoColor=white)](mailto:joseph.m.muiruri094@gmail.com)

💼 **Work with me:** Explore my [services & capabilities](https://muiruri.top/capabilities/) or [get in touch](https://muiruri.top/contact/) for freelance gigs, k3s/Cloudflare setups, SEO audits, or governed AI/MCP builds.

---

### What I Build
I design, containerize, and operate production web, automation, and AI systems end-to-end—bridging **Python/Django backend engineering** with **AWS cloud architecture, Kubernetes, CI/CD, and observability**.

---

## Featured Production Systems

### 1. RentFlow — Multi-Tenant Property Management & Governed AI Platform
🔗 **Live:** [telmacsolutions.co.ke](https://www.telmacsolutions.co.ke/) · [Case Study](https://muiruri.top/)  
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

### 2. Ruiru Titans & Multi-App Kubernetes (k3s) GitOps Platform
🔗 **Live:** [ruirutitans.com](https://ruirutitans.com/) · [muiruri.top](https://muiruri.top/)  
**Stack:** `Python` · `Django` · `React` · `Next.js` · `MySQL` · `Docker` · `Kubernetes (k3s)` · `Helm` · `Argo CD` · `Traefik` · `Cloudflare` · `Prometheus` · `Blackbox Exporter` · `Grafana` · `Loki & Promtail` · `OpenTelemetry` · `GitHub Actions` · `GHCR`

Cloud-native community football platform supporting 40–50 active players (automated league tables, Golden Boot/assists/weekly MVP leaderboards, category-based team generation, interactive tactical pitch) running alongside my portfolio on a self-managed multi-namespace Kubernetes (`k3s`) cluster:
- **Edge Security & Multi-App Routing:** Isolated namespaces (`ruirutitans`, `portfolio`, `monitoring`, `argocd`) behind **Cloudflare Edge** (`Full (strict)` Origin TLS) and **Traefik** host-based Ingress on a single Linux VPS, with persistent volumes and nightly MySQL backup CronJobs.
- **GitOps CI/CD (Argo CD):** **GitHub Actions** tests, builds, and pushes SHA-tagged images to **GHCR** and auto-bumps `k8s/` manifest tags, synced continuously by **Argo CD** (`selfHeal: true`, `prune: false`) for zero-downtime rollouts.
- **Multi-App AI Observability & Capped Centralized Logging:** Resource-tuned Helm stack (**Prometheus**, **Blackbox Exporter**, **Grafana** with Gmail SMTP Unified Alerting, and capped **Grafana Loki + Promtail** with `7d`/`3Gi` retention) plus a plug-and-play multi-app AI observability layer (cluster-wide `ServiceMonitor` auto-discovery, standardized `ai_*`/`mcp_*` metrics, fail-open **OpenTelemetry GenAI** tracing, immutable `AIExecutionLog`, and CI golden eval gates).

<p align="center">
  <img src="assets/ruirutitans-architecture.jpg" alt="Kubernetes (k3s) GitOps and Observability Architecture" width="820" />
</p>

<p align="center">
  <img src="assets/k3s-ai-observability-logging.jpg" alt="Multi-App AI Observability and Capped Centralized Logging Architecture" width="820" />
</p>

<p align="center">
  <img src="assets/ruirutitans-home.png" alt="Ruiru Titans Club Portal" width="48%" />
  &nbsp;
  <img src="assets/ruirutitans-table.png" alt="Ruiru Titans Live League Standings" width="48%" />
</p>

<p align="center">
  <img src="assets/k3s-argocd-topology.png" alt="Argo CD Live Kubernetes Topology (IP Masked)" width="820" />
</p>

<p align="center">
  <img src="assets/k3s-grafana-ai-observability.png" alt="Grafana Multi-App AI and MCP Observability Dashboard" width="48%" />
  &nbsp;
  <img src="assets/k3s-grafana-k8s-metrics.png" alt="Grafana Kubernetes Namespace Resource Monitoring" width="48%" />
</p>

---

## Featured Production Systems — Additional Platform
- **CleaHub Marketplace** ([cleahub.co.ke](https://cleahub.co.ke/)) — Multi-tenant repairs, retail POS, and boda boda dispatch SaaS built with Django, React, and PostgreSQL.

## Technical Writing & Incident Postmortems
Read full engineering deep-dives on [muiruri.top/articles/](https://muiruri.top/articles/):
- [How to Add AI & MCP to an Existing Business App Without Letting It Hallucinate Your Money](https://muiruri.top/articles/adding-safe-ai-and-mcp-to-existing-business-apps/)
- [One Database, Zero Data Leaks: How to Build Secure Multi-Tenant Business Apps](https://muiruri.top/articles/building-secure-multi-tenant-business-apps/)
- [What Actually Helps Websites and Posts Rank High on Google (Beyond Basic SEO)](https://muiruri.top/articles/how-websites-rank-high-on-google/)
- [Adding Free Google Sign-In to Next.js & Kubernetes (k3s): Real Production Bugs and Fixes](https://muiruri.top/articles/google-oauth-nextjs-k3s-production-lessons/)
- [Why One Expired Token Took Down Production (503): Lessons From k3s, GHCR & Argo CD](https://muiruri.top/articles/k3s-expired-ghcr-secret-503-postmortem/)
- [Beyond Meta Tags: Technical SEO, Security Hardening & Agentic Discovery in Production](https://muiruri.top/articles/beyond-meta-tags-technical-seo-agentic-discovery/)
- [Agentic AI Web Readiness: Why 4/4 Agentic Browsing Matters for Modern Businesses](https://muiruri.top/articles/agentic-ai-web-readiness-standard/)

---

## AWS Cloud, IaC & Observability Highlights
- **High Availability & Auto Scaling:** Reusable AMIs, Launch Templates, Application Load Balancer (ALB), and Multi-AZ Auto Scaling Groups in private subnets triggered by CloudWatch CPU alarms, validated under load testing.
- **Infrastructure as Code & Multi-AZ RDS:** Segmented VPCs (public/private subnets, Internet Gateway, route tables, least-privilege Security Groups) provisioned via **Terraform** and **AWS CloudFormation**, integrated with **Multi-AZ Amazon RDS MySQL** for automatic failover.
- **Observability & Alerting:** Real-time **AWS CloudWatch** dashboards and CPU threshold alarms wired to **Amazon SNS**, alongside **Prometheus** and **Grafana** for metrics and monitoring.

---

## Core Stack & Certifications

| Area | Technologies |
| :--- | :--- |
| **Backend & Web** | Python, Django, Django REST Framework, React, Next.js, TypeScript, REST APIs, Multi-Tenant Architecture |
| **Cloud (AWS) & IaC** | EC2, RDS (Multi-AZ), S3, Lambda, ECS, EKS, VPC, ALB, ASG, Terraform, CloudFormation, SNS, IAM |
| **DevOps, GitOps & Infra** | Docker, Kubernetes (`k3s`), Helm, Argo CD (GitOps), GitHub Actions, GHCR, Traefik, Cloudflare (DNS & Origin TLS), Linux, Windows |
| **Observability** | Prometheus, Blackbox Exporter, Grafana (Unified Alerting & SMTP), Grafana Loki & Promtail, OpenTelemetry, Node Exporter, AWS CloudWatch |
| **Databases & AI** | PostgreSQL, MySQL, MongoDB, Model Context Protocol (MCP), LLM APIs, Deterministic Grounding, AI Golden Evals |

**Certifications:**
- **AWS Certified Solutions Architect – Associate** (2025)
- **AWS Certified Cloud Practitioner** (2025)
- **Agentic AI: POC to Production on AWS** — BeSA (2026)
- **Introduction to Kubernetes (LFS158)** — The Linux Foundation (2025)
- **Huawei Certified Network Associate (HCNA)** (2019)
