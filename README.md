# Taha Yağız Güler

**Cloud and DevOps engineer at P3 Group.** I automate infrastructure that doesn't break at 3am.

[![tahayagizguler.cloud](https://img.shields.io/badge/tahayagizguler.cloud-0b0b0c?style=flat-square&logo=icloud&logoColor=7aa7ff)](https://tahayagizguler.cloud) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0b0b0c?style=flat-square&logo=linkedin&logoColor=0A66C2)](https://www.linkedin.com/in/tahayagizguler) [![dev.to](https://img.shields.io/badge/dev.to-0b0b0c?style=flat-square&logo=devdotto&logoColor=white)](https://dev.to/tahayagizguler) [![GitLab](https://img.shields.io/badge/GitLab-0b0b0c?style=flat-square&logo=gitlab&logoColor=FC6D26)](https://gitlab.com/tahayagizguler) [![Email](https://img.shields.io/badge/yagizguler7@gmail.com-0b0b0c?style=flat-square&logo=gmail&logoColor=EA4335)](mailto:yagizguler7@gmail.com)

### Now

- **P3 AI Engine:** building an AI-driven testing framework on Claude Code. Agents use the platform the way real users do and turn what they find into permanent automated tests, run in Azure Pipelines.
- **Network benchmark data:** Python pipelines on Azure and Databricks that turn raw drive-test measurements into deliverables for campaigns in 10+ countries (~110 GB in a single campaign).

Most of that work lives in Azure DevOps, so this profile shows my side projects.

### Stack

<img src="https://skillicons.dev/icons?i=azure,aws,gcp,docker,kubernetes,terraform,ansible,githubactions,gitlab,jenkins,prometheus,grafana,python,go,bash,ts,postgres&theme=dark&perline=17" alt="Azure, AWS, GCP, Docker, Kubernetes, Terraform, Ansible, GitHub Actions, GitLab, Jenkins, Prometheus, Grafana, Python, Go, Bash, TypeScript, PostgreSQL">

Also Helm, ArgoCD, Terragrunt, Databricks, ClickHouse, k6, MCP and n8n.

### Selected projects

| Project | What it is | Stack |
| --- | --- | --- |
| [Secure container deployment on EKS](https://github.com/tahayagizguler/k8s-app-deployment-go) | Go service on Kubernetes with Helm, ArgoCD GitOps and Ingress-NGINX, shipped through a full CI/CD pipeline | Go · Kubernetes · Helm · ArgoCD |
| [Multi-environment infrastructure lab](https://github.com/tahayagizguler/terragrunt-ansible-lab) | Dev, staging and prod on AWS with isolated state per environment and strict IAM | Terraform · Terragrunt · Ansible |
| Oracle natural-language MCP server | Ask an Oracle database questions in plain language from Claude Code or Cursor | Python · MCP · Docker |
| [Cloud Resume Challenge](https://github.com/tahayagizguler/cloudresumeAWS) | My portfolio site and its visitor counter, fully serverless | AWS · Terraform · Python |

<details>
<summary>How tahayagizguler.cloud runs</summary>

```mermaid
flowchart LR
    V[Visitor] --> R[Route 53] --> CF[CloudFront] --> S3[(S3 static site)]
    GA[GitHub Actions] -. sync on push .-> S3
    V -. page script .-> API[API Gateway] --> L[Lambda, Python] --> DB[(DynamoDB)]
    TF[Terraform] -. provisions .-> CF & API & DB
```

</details>

### Certifications

GitHub Advanced Security (GH-500) · [Azure Administrator Associate (AZ-104)](https://learn.microsoft.com/en-us/users/yazgler-6110/credentials) · [Google Cloud Digital Leader](https://www.credly.com/badges/800146bf-e013-43fa-856f-4b094d72cbc1/linked_in_profile) · [Azure Fundamentals (AZ-900)](https://learn.microsoft.com/en-us/users/yazgler-6110/credentials/61b1801d43bb47a1)

### Writing

<!-- BLOG-POST-LIST:START -->
- [AI Destekli Full-Stack Geliştirme: Servisler Arası İletişim ve Dockerization](https://dev.to/tahayagizguler/ai-destekli-full-stack-gelistirme-servisler-arasi-iletisim-ve-dockerization-1o9j)
- [Mattermost Kurulumu, Zoom Entegrasyonu ve CI/CD Pipeline Bildirimleri](https://dev.to/tahayagizguler/mattermost-kurulumu-zoom-entegrasyonu-ve-cicd-pipeline-bildirimleri-e8b)
- [Bildirimleri Otomatikleştirmek: GitHub ve Sunucu İzleme için Discord Botu](https://dev.to/tahayagizguler/bildirimleri-otomatiklestirmek-github-ve-sunucu-izleme-icin-discord-botu-30ml)
- [AWS VPC Networking — Public Subnet, Private Subnet ve 3-Tier Mimari](https://dev.to/tahayagizguler/aws-vpc-networking-public-subnet-private-subnet-ve-3-tier-mimari-1p7g)
- [Prometheus ve Grafana&#39;yı Derinlemesine Anlamak — TSDB, PromQL ve Custom Exporter](https://dev.to/tahayagizguler/prometheus-ve-grafanayi-derinlemesine-anlamak-tsdb-promql-ve-custom-exporter-1enp)
- [Container İçine Giremiyorum — Ve Bu İyi Bir Şey: Distroless Image&#39;lar](https://dev.to/tahayagizguler/container-icine-giremiyorum-ve-bu-iyi-bir-sey-distroless-imagelar-hik)
- [Kubernetes Probe&#39;larını Bozarak Öğrenmek — Liveness, Readiness ve Startup](https://dev.to/tahayagizguler/kubernetes-probelarini-bozarak-ogrenmek-liveness-readiness-ve-startup-3meh)
- [Terraform + Terragrunt + Ansible: A Hands-On Learning Journey](https://dev.to/tahayagizguler/terraform-terragrunt-ansible-a-hands-on-learning-journey-jed)
- [Building an AI-Powered Email Routing Agent with N8N, OpenRouter, and PostgreSQL](https://dev.to/tahayagizguler/building-an-ai-powered-email-routing-agent-with-n8n-openrouter-and-postgresql-12ga)
- [Claude Code&#39;un Gücünü, Anthropic API Bağımlılığı Olmadan Ücretsiz Modellerle &lpar;OpenRouter&rpar; Kullanmak](https://dev.to/tahayagizguler/claude-codeun-gucunu-anthropic-api-bagimliligi-olmadan-ucretsiz-modellerle-openrouter-kullanmak-4fim)
<!-- BLOG-POST-LIST:END -->
