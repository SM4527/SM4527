### Hi, I'm Sivanandam (Siva) Manickavasagam

Database and infrastructure leader in Houston. I manage a team of 20 DBAs and cloud engineers that keeps a large Oracle ERP landscape highly available across on-prem data centers and the cloud.

**What I work on**
- **Oracle ERP platforms:** Oracle E-Business Suite and Oracle Fusion Cloud ERP on OCI
- **Availability and resilience:** high availability, disaster recovery, and business continuity for business-critical systems
- **Cloud and automation:** AWS, OCI, Terraform, Ansible, Jenkins, Kubernetes
- **Agentic AI:** building AI agents and apps with Claude Code and MCP

**What's here**
- **Prism suite** (self-hosted, privacy-first portfolio and insider research):
  ```mermaid
  flowchart LR
    F[FolioPrism<br/>holdings and funds] --> M[prism-mcp]
    S[SignalPrism<br/>SEC Form 4 buys] --> M
    F -. watch list .-> S
    M --> L[LM Studio<br/>local AI model]
    M --> B[PrismBrief<br/>weekly brief + Pushover]
  ```
  - [FolioPrism](https://github.com/SM4527/folioprism): Prism View unpacks ETFs and mutual funds to show overlap, your top 50 underlying stocks with per-fund attribution, sectors, regions, style box, and bonds vs. a benchmark.
  - [SignalPrism](https://github.com/SM4527/signalprism): tracks SEC Form 4 insider buys for your holdings, filters noise (grants, plans, ESPP), scores and clusters real purchases, adds a valuation snapshot (P/E at the insider's price, 200-day average, 52-week range), and sends Pushover alerts.
  - [prism-mcp](https://github.com/SM4527/prism-mcp): read-only MCP server that lets a local AI model (Qwen3 4B in LM Studio) query FolioPrism and SignalPrism. Percentages only by default, loopback-only.
  - [PrismBrief](https://github.com/SM4527/prismbrief): scheduled local CLI that turns prism-mcp data into weekly Markdown briefs, with a daily watchdog and Pushover alerts.
- **[ai-digital-twin](https://github.com/SM4527/ai-digital-twin):** an AI agent that answers questions about my career, built with Gradio and deployed on Hugging Face ([try it live](https://huggingface.co/spaces/SM4527/ai-digital-twin))
- **EKS on Terraform series:** deploy an EKS cluster and its common add-ons with Terraform
  - [EKS-Terraform](https://github.com/SM4527/EKS-Terraform): the base cluster
  - [EKS-Nginx-Ingress](https://github.com/SM4527/EKS-Nginx-Ingress) · [EKS-Jenkins](https://github.com/SM4527/EKS-Jenkins) · [EKS-Prometheus-Grafana](https://github.com/SM4527/EKS-Prometheus-Grafana) · [EKS-Cluster-Autoscaler](https://github.com/SM4527/EKS-Cluster-Autoscaler)

**Connect:** [LinkedIn](https://www.linkedin.com/in/siva-tech-leader)
