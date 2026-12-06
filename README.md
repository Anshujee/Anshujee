<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A1120,100:0078D4&height=180&section=header&text=Anshu%20Jee&fontSize=48&fontColor=FFFFFF&fontAlignY=42" width="100%" alt="Anshu Jee" />

  <h2>Senior DevSecOps Engineer | Azure Cloud Engineer</h2>
  <p><strong>Azure DevOps SME · Cloud Infrastructure · Infrastructure as Code · Automation</strong></p>
  <p>Building secure, scalable and governed Azure environments through repeatable engineering practices.</p>

  <a href="https://www.linkedin.com/in/jee-anshu"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:jeeanshu24@gmail.com" title="jeeanshu24@gmail.com"><img src="https://img.shields.io/badge/Email-jeeanshu24%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="tel:+917903494269" title="7903494269 / 7084508684"><img src="https://img.shields.io/badge/Contact-7903494269%20%2F%207084508684-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="Contact" /></a>
  <a href="https://github.com/Anshujee"><img src="https://img.shields.io/badge/GitHub-Portfolio-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
</div>

## About Me

I am a DevSecOps and Azure Cloud Engineer with a focus on cloud infrastructure, platform engineering and operational automation. My work centers on Azure Landing Zones, secure networking, Infrastructure as Code (IaC), reusable CI/CD pipelines and cloud governance.

I focus on reducing manual operational effort, improving deployment consistency, strengthening security controls and optimizing cloud resource utilization through automation.

## Core Competencies

| Domain | Technical focus |
| --- | --- |
| Azure Cloud Infrastructure | Landing Zones, multi-subscription architecture, virtual machines, App Service, AKS |
| Cloud Automation | Azure Automation runbooks, PowerShell, Python, VM scheduling, resource lifecycle management |
| Infrastructure as Code | Terraform, Bicep, reusable modules, environment isolation |
| DevSecOps & CI/CD | Azure DevOps, GitHub Actions, security scanning, deployment validation, drift detection |
| Networking & Security | Hub-spoke VNets, Azure Firewall, Application Gateway WAF, VPN Gateway, ExpressRoute, Bastion, NSGs |
| Governance & FinOps | Microsoft Entra ID, Azure RBAC, Azure Policy, Key Vault, Defender for Cloud, tagging, budgets |
| Containers & Observability | Docker, Kubernetes, Helm, Flux GitOps, Trivy, Azure Monitor, Log Analytics, Prometheus, Grafana |

## Featured Projects

### [Azure Landing Zone — Infrastructure as Code](https://github.com/Anshujee/azure-landing-zone-iac)
Multi-region Azure reference architecture for India (primary) and USA (disaster recovery), with modular infrastructure and subscription-level isolation.

- Hub-spoke networking, shared platform services, governance and observability.
- Reusable Terraform and Bicep modules for consistent infrastructure provisioning.
- Separate development, UAT and production environments.

**Stack:** Azure · Terraform · Bicep · Azure Policy · Azure Networking

### [Azure Automation & FinOps Runbooks](https://github.com/Anshujee/azure-finops-automation-runbooks)
Operational automation focused on reducing repetitive tasks and unnecessary cloud expenditure.

- VM start/stop scheduling for non-production workloads outside business hours.
- Orphaned resource detection and cleanup workflows, patch automation and cost-tagging policies.
- Monitoring and budget alerts to support operational visibility.

**Stack:** Azure Automation · PowerShell · Python · Azure Monitor · Cost Management

### [Reusable DevSecOps CI/CD Pipelines](https://github.com/Anshujee/azure-devsecops-pipelines)
Reusable multi-stage pipeline templates for consistent and security-aware infrastructure delivery.

- Infrastructure validation, security scanning, cost estimation, deployment and drift detection.
- PowerShell-based drift checks and reusable pipeline stages.

**Stack:** Azure DevOps · GitHub Actions · Terraform · PowerShell

### [Three-Tier Application on AKS](https://github.com/Anshujee/Project_Azure_3tire_web_appliction)
End-to-end containerized application delivery using Azure Kubernetes Service and GitOps practices.

- Infrastructure provisioning with Terraform and application deployment with Helm and Flux.
- CI/CD, Trivy security scanning and monitoring with Prometheus and Grafana.

**Stack:** AKS · Docker · Terraform · Helm · Flux · Azure DevOps · Trivy

### [Azure Migration & Disaster Recovery Blueprint](https://github.com/Anshujee/azure-dr-migration-blueprint)
A structured approach to workload migration and disaster recovery planning.

- 6R workload assessment, migration wave planning, cutover and rollback runbooks.
- Disaster recovery readiness validation.

**Focus:** Cloud Migration · Business Continuity · Disaster Recovery

## Azure Landing Zone — Reference Architecture

The following conceptual design illustrates my focus on secure, governed and automated Azure platforms. It represents a multi-region design, not a claim of a live production deployment.

![Azure Landing Zone reference architecture](assets/azure-landing-zone.png)

| Architecture layer | Design focus |
| --- | --- |
| Identity & governance | Entra ID, management groups, RBAC, Azure Policy and cost allocation |
| Connectivity | Regional hub-spoke networking, firewall, WAF and hybrid connectivity |
| Workloads | Production and non-production isolation, application and data services |
| Operations | Automation runbooks, monitoring, logging and cost management |
| Resilience | Primary and secondary regional design; workload-specific replication and failover planning |

## Cloud Automation — Engineering Approach

```mermaid
flowchart LR
    A[Scheduled runbook] --> B[Discover tagged non-prod VMs]
    B --> C[Evaluate schedule and exclusions]
    C --> D{Eligible for action?}
    D -->|Yes| E[Start or deallocate VM]
    D -->|No| F[Skip VM]
    E --> G[Log results and failures]
    F --> G
```

For VM lifecycle automation, my preferred design is to use explicit workload opt-in tags, managed identity, least-privilege permissions, dry-run validation and execution logging. Production and critical workloads should remain excluded unless explicitly approved. Deallocation reduces compute charges; storage and other associated resources may still incur costs.

## Technology Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=azure,terraform,powershell,python,githubactions,docker,kubernetes,prometheus,grafana,git&perline=10" alt="Azure, Terraform, PowerShell, Python, GitHub Actions, Docker, Kubernetes, Prometheus, Grafana and Git" />
</div>

## Engineering Priorities

- **Security by design:** least-privilege access, policy-driven governance and security validation.
- **Automation first:** repeatable infrastructure delivery and operational workflows.
- **Reliability:** monitoring, controlled changes and disaster recovery planning.
- **Cost awareness:** resource utilization, lifecycle management and cost accountability.

## Connect With Me

I welcome professional conversations around Azure Cloud Engineering, DevSecOps, platform engineering and infrastructure automation.

**LinkedIn:** [Anshu Jee](https://www.linkedin.com/in/jee-anshu) · **Email:** [jeeanshu24@gmail.com](mailto:jeeanshu24@gmail.com) · **Contact:** [7903494269](tel:+917903494269) / [7084508684](tel:+917084508684) · **GitHub:** [Anshujee](https://github.com/Anshujee)
