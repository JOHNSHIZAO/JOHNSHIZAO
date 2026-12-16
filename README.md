<div align="center">

# John Zao (張時造)

**AWS cloud security, drawn and built.**

Cloud security · AWS-first (AWS 80% / Azure 20%) · Terraform · Detection & response · Aspiring space-industry cloud security architect

</div>

---

## About me

I build secure AWS foundations with Terraform and explain *why* each control exists.
After about five years in interior design, I moved into cloud security; I currently work as an MIS and am preparing for cloud security roles, with a long-term goal of becoming a **cloud security architect in the space industry**.

What you will find here:

- **Secure-by-default infrastructure**: private workloads, no SSH, least-privilege pipeline identities, encryption with customer managed keys.
- **Guardrails as code**: pull-request security gates, custom policy checks, drift detection, and cost guardrails.
- **Clear documentation**: architecture diagrams, decision records, and the trade-offs behind them.

The **Secure Orbit** series (YouTube) walks through these designs as architecture diagrams, in English with Chinese subtitles.

## Portfolio

| Project | What it shows | Status |
|---|---|---|
| AWS Terraform Cloud Foundation | Secure AWS foundation in Terraform: private EC2 behind an HTTPS ALB, no SSH (SSM only), VPC endpoints instead of NAT, GitHub OIDC pipeline with least-privilege roles and a permissions boundary, customer managed KMS key, multi-region CloudTrail, Trivy + custom Rego security gate, drift detection, automatic dev teardown, flow logs / ALB access logs / app logs | MVP done (tickets 01–08); prod environment in progress |
| Secure Software Supply Chain | Securing the build and delivery path: dependency and secret scanning, pinned actions, SBOM, artifact signing and provenance | Work in progress (planned scope) |
| Cloud Security Detection & Response | Detection and response on AWS: findings to alerts, triage runbooks, automated containment | Work in progress (planned scope) |
| Dynamic Decoy Generator | Deception concept: generating decoy resources to detect and study attacker behavior | Concept |

> Portfolio repositories are being prepared for public release; links will be added here.

## Certifications

- AWS Certified Solutions Architect – Associate (SAA)
- AWS Certified Cloud Practitioner (CCP)
- Microsoft Certified: Azure Fundamentals (AZ-900)
- ISO/IEC 27001 Lead Auditor
- Google Cybersecurity Certificate

## Skills

`AWS` `Terraform` `IAM / OIDC` `KMS` `CloudTrail` `VPC networking` `GitHub Actions` `Trivy` `Rego / policy as code` `Azure (fundamentals)` `ISO 27001`

## Find me

- LinkedIn: [Shizao (John) Zhang](https://www.linkedin.com/in/%E5%BC%B5%E6%99%82%E9%80%A0mayer/)
- YouTube (Secure Orbit): [@TheJohnZao](https://www.youtube.com/@TheJohnZao)
- X: [@TheJohnZao](https://x.com/TheJohnZao)

Open to cloud security roles from early 2027. The best way to reach me is LinkedIn.

---

<sub>All demos run in my own AWS sandbox. No client or employer environments, account IDs, keys or IP addresses are published here.</sub>
