# Adari Bain — Kubernetes Security Engineer

**CKA · CKS · AWS Solutions Architect** · Toronto, Canada · Founder of **CloudKanata**

I build and harden Kubernetes on **AWS, Google Cloud (GKE) and bare metal**, all as code.

I harden Kubernetes clusters for small teams that don't have a security engineer:
fixed price, fixed scope, a 1-page report with your top 10 fixes, then I can implement them.

**Need this for your team?** cloudkanata@gmail.com · [LinkedIn](https://www.linkedin.com/in/adaribain)

## What I build

| Repo | What it shows |
| --- | --- |
| [Kubernetes-CKS-Security-Labs](https://github.com/planb438/Kubernetes-CKS-Security-Labs) | My 12-phase Kubernetes security platform and 20+ CKS-level labs: Kyverno, Pod Security, NetworkPolicies, audit logs, encryption at rest, image signing, all through Argo CD |
| [aws-k8s-lab](https://github.com/planb438/aws-k8s-lab) | Terraform + kubeadm cluster on AWS with hardening built in: IMDSv2, encrypted volumes, audit logging, secrets encryption |
| [homelab](https://github.com/planb438/homelab) | My running platform: Terraform + Ansible build a 3-node kubeadm cluster on KVM; Argo CD GitOps deploys dev/stage/prod with Traefik, cert-manager, Sealed Secrets, Kyverno and NetworkPolicies. Lab copies of my live sites with logins and PostgreSQL. Cloud side on Google Cloud (GKE). [Read the guide](https://github.com/planb438/homelab/blob/main/docs/lab-guide.md) |
| [crime-platform](https://github.com/planb438/crime-platform) | Kubernetes-native data platform: Python ingestion, PostgreSQL, dashboards |
| [system-administration-scripts](https://github.com/planb438/system-administration-scripts) | Python, Bash and SQL automation for Linux, AWS and PostgreSQL |

## Services (CloudKanata)

- **Kubernetes Security Check:** kube-bench, Kubescape and Trivy scan with a prioritized fix list
- **Secure Supply Chain:** Cosign signing, Kyverno image verification, SBOMs (Syft) and CVE gates (Grype) in CI
- **Cluster Hardening Sprint:** RBAC, Pod Security, NetworkPolicies, Falco runtime alerts, Velero backups, docs and handover

**Case study:** [Hardening a Kubernetes platform end to end (PDF)](https://cloudkanata.ca/assets/CloudKanata_Case_Study_K8s_Hardening.pdf) · **DIY:** ready-to-run lab kits, tested on AWS and GKE, at [cloudkanata.ca/shop](https://cloudkanata.ca/shop/)

## Learn with me

Step-by-step install and Kubernetes security tutorials on YouTube: [Adari Bain | TechShorts](https://www.youtube.com/@adaribain)
