# 🚀 Awesome Infrastructure As Code & Cloud Orchestration

<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Infrastructure As Code & Cloud Orchestration Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Infrastructure-As-Code-Cloud-Orchestration?style=social" alt="GitHub_Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Infrastructure-As-Code-Cloud-Orchestration?style=social" alt="GitHub forks" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Infrastructure-As-Code-Cloud-Orchestration?style=flat-square&color=blue" alt="License" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

<p align="center">
  <strong>A curated list of top Infrastructure as Code (IaC) engines, cloud orchestration platforms, TACOS (Terraform Automation and Collaboration Software), configuration management tools, GitOps controllers, and policy-as-code frameworks.</strong>
</p>

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS & Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source Equivalents & Tools](#-open-source-equivalents--tools)
  - [🏗️ Core Infrastructure as Code (IaC) Provisioning Engines](#️-core-infrastructure-as-code-iac-provisioning-engines)
  - [🌮 Self-Hosted TACOS & IaC CI/CD Orchestrators](#-self-hosted-tacos--iac-cicd-orchestrators)
  - [☸️ Kubernetes-Native Cloud Control Planes & GitOps](#️-kubernetes-native-cloud-control-planes--gitops)
  - [⚙️ Configuration Management & Immutable Image Builders](#️-configuration-management--immutable-image-builders)
  - [🛡️ Policy-as-Code, Drift Detection & Cloud Security Scanners](#️-policy-as-code-drift-detection--cloud-security-scanners)
  - [🌐 Developer Platforms, Environments & Kubernetes Add-ons](#-developer-platforms-environments--kubernetes-add-ons)
- [⭐ Star History](#-star-history)
- [💖 Support & Community](#-support--community)
- [🤝 Contributing](#-contributing)

---

## 📊 Sector Overview & Market Dynamics

The global **Infrastructure as Code (IaC) and Cloud Orchestration** market is currently estimated between **$1.2 billion and $1.6 billion**, projected to expand aggressively past **$8.5 billion to $9.4 billion by 2034** at an impressive compound annual growth rate (**CAGR of ~22% to 24.5%**). 

The market dynamics exhibit **moderate fragmentation with specialized sub-sector concentration**: while hyperscalers (Microsoft Azure, AWS, Google Cloud) and established enterprise giants (HashiCorp / IBM) dominate baseline foundational provisioning, a vibrant ecosystem of specialized TACOS providers (Spacelift, env0, Scalr, Pulumi) and CNCF GitOps/Kubernetes-native control planes (Argo CD, Flux, Crossplane) captures high-value developer workflow, governance, and multi-cloud orchestration demands.

---

## ☁️ SaaS/Hosted Platforms

The table below compiles leading commercial and managed cloud IaC automation platforms, ranked in descending order by **Company Size (Revenue / Enterprise Valuation)**.

| SaaS / Hosted Product | Company Size (Valuation / Revenue) | Starting Tier Pricing | Free Tier / Trial Limits | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Resource Manager (ARM) & Bicep](https://azure.microsoft.com/services/arm/)** | **~$3.1 Trillion** market cap (Microsoft) | **$0.00** management plane fee; pay for provisioned underlying Azure resources | **Free forever** management plane; 12 months free popular services + $200 credits for 30 days | Native management and deployment fabric for declarative Azure infrastructure via Bicep/JSON templates. |
| **[AWS CloudFormation & CDK](https://aws.amazon.com/cloudformation/)** | **~$2.2 Trillion** market cap (Amazon) | **$0.00** for native AWS resources; $0.0009 per handler operation for 3rd-party registry extensions | **Free forever** for all native `AWS::*` resources; 1,000 free 3rd-party/hook handler operations per month | Declarative infrastructure modeling engine provisioning native and 3rd-party cloud resources across AWS. |
| **[Google Cloud Infrastructure Manager](https://cloud.google.com/infrastructure-manager)** | **~$2.1 Trillion** market cap (Alphabet) | **$1.00** per resource-year ($0.0000000317/sec) for paid Terraform versions (>1.5.7) | **Free forever** for open-source Terraform (≤1.5.7); 500 concurrent managed resources/mo free for newer versions | Fully managed service to automate, govern, and deploy Google Cloud infrastructure with Terraform configurations. |
| **[HCP Terraform (Terraform Cloud)](https://www.hashicorp.com/products/terraform)** | **$6.4 Billion** valuation (Acquired by IBM) / ~$650M ARR | **$0.00014 per hour** (~$0.10/resource/mo) on Essentials tier | **Free forever** up to 500 managed resources per month, unlimited users, and 1 concurrent execution | Managed SaaS for Terraform providing remote state locking, private module registries, and collaborative runs. |
| **[HashiCorp Cloud Platform (HCP)](https://cloud.hashicorp.com/)** | **$6.4 Billion** valuation (IBM) | **$0.015 to $0.03/hour** starting tier (e.g., HCP Vault / Consul / Waypoint) | **$50 free credits** upon signup for testing HCP managed clusters across 30 days | Unified cloud platform hosting managed HashiCorp workflows (Terraform, Vault, Consul, Packer, and Waypoint). |
| **[Octopus Deploy](https://octopus.com/)** | **~$625 Million** valuation / ~$83 Million ARR | **$10 per target/month** or custom tier based on target machine scale | **Free forever** for up to 10 deployment targets, 10 projects, 10 users, 1 space, and 5 concurrent tasks | Continuous delivery and release orchestration platform with native multi-cloud and Kubernetes runbooks. |
| **[Pulumi Cloud](https://www.pulumi.com/product/pulumi-cloud/)** | **~$390 Million** valuation / ~$20 Million ARR | **$40 per month** (Essentials tier, up to 500 managed resources) | **Free forever** for 1 user, unlimited stacks, unlimited updates, and up to 500 workflow deployment minutes/mo | Managed backend for Pulumi featuring state locking, secrets management, team RBAC, and AI deployment insights. |
| **[Spacelift](https://spacelift.io/)** | **~$150M - $200M** est. valuation (Series C) / ~$18 Million ARR | **$399 per month** (Starter plan with 10 users and 2 worker pools) | **Free forever** for up to 2 users, 1 concurrent execution run, 1 API key, and full multi-IaC support | Sophisticated orchestration and CI/CD platform for OpenTofu, Terraform, Pulumi, CloudFormation, and Kubernetes. |
| **[env0](https://www.env0.com/)** | **~$72 Million** valuation / ~$8 Million ARR | Custom quote starting tier (Cloud Navigator for unlimited concurrency) | **Free forever** for up to 250 deployment runs per month, 30 active environments, and unlimited users | Collaborative cloud environment management platform offering drift detection, cost tracking, and self-service. |
| **[Scalr](https://www.scalr.com/)** | **~$30M - $40M** est. valuation / ~$5.3 Million ARR | **$0.99 per run** (pay-as-you-go run-based pricing past monthly allowance) | **Free forever** for up to 50 runs per month, 5 concurrent runs, and full OPA policy enforcement included | Remote operations backend and hierarchical governance management platform built for Terraform and OpenTofu. |

---

## 🔓 Open-Source Equivalents & Tools

Free and open-source software (FOSS) IaC engines, self-hosted TACOS orchestration servers, Kubernetes control planes, configuration management tools, and policy scanners. Repositories in each section are sorted in **descending order by GitHub Stars_Count**.

### 🏗️ Core Infrastructure as Code (IaC) Provisioning Engines

* **[Terraform (hashicorp/terraform)](https://github.com/hashicorp/terraform)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/terraform?style=social&color=white)](https://github.com/hashicorp/terraform/stargazers) - Declarative multi-cloud infrastructure provisioning CLI tool using HashiCorp Configuration Language (HCL).
* **[OpenTofu (opentofu/opentofu)](https://github.com/opentofu/opentofu)** [![GitHub_Stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white)](https://github.com/opentofu/opentofu/stargazers) - Truly open-source fork of Terraform under the Linux Foundation featuring state encryption, provider registry independence, and backwards compatibility.
* **[SST (sst/sst)](https://github.com/sst/sst)** [![GitHub_Stars](https://img.shields.io/github/stars/sst/sst?style=social&color=white)](https://github.com/sst/sst/stargazers) - Full-stack cloud infrastructure framework (with the newer Ion engine powered by Pulumi and Terraform providers) for TypeScript/Go developers.
* **[Pulumi (pulumi/pulumi)](https://github.com/pulumi/pulumi)** [![GitHub_Stars](https://img.shields.io/github/stars/pulumi/pulumi?style=social&color=white)](https://github.com/pulumi/pulumi/stargazers) - Modern infrastructure as code platform enabling cloud resources definition in TypeScript, Python, Go, C#, Java, and YAML.
* **[Winglang (winglang/wing)](https://github.com/winglang/wing)** [![GitHub_Stars](https://img.shields.io/github/stars/winglang/wing?style=social&color=white)](https://github.com/winglang/wing/stargazers) - Cloud-oriented programming language unifying infrastructure definition and runtime logic into a single target.
* **[cdktf (hashicorp/terraform-cdk)](https://github.com/hashicorp/terraform-cdk)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/terraform-cdk?style=social&color=white)](https://github.com/hashicorp/terraform-cdk/stargazers) - Cloud Development Kit for Terraform allowing you to generate HCL from TypeScript, Python, C#, Java, or Go.

### 🌮 Self-Hosted TACOS & IaC CI/CD Orchestrators

* **[Terragrunt (gruntwork-io/terragrunt)](https://github.com/gruntwork-io/terragrunt)** [![GitHub_Stars](https://img.shields.io/github/stars/gruntwork-io/terragrunt?style=social&color=white)](https://github.com/gruntwork-io/terragrunt/stargazers) - Thin orchestration layer providing extra tools to keep OpenTofu/Terraform configurations DRY, manage multi-account state, and orchestrate dependency graphs.
* **[Atlantis (runatlantis/atlantis)](https://github.com/runatlantis/atlantis)** [![GitHub_Stars](https://img.shields.io/github/stars/runatlantis/atlantis?style=social&color=white)](https://github.com/runatlantis/atlantis/stargazers) - Production-proven pull-request automation server for Terraform and OpenTofu enabling collaborative GitOps workflows.
* **[Digger (diggerhq/digger)](https://github.com/diggerhq/digger)** [![GitHub_Stars](https://img.shields.io/github/stars/diggerhq/digger?style=social&color=white)](https://github.com/diggerhq/digger/stargazers) - Open-source IaC orchestrator running Terraform and OpenTofu natively within existing CI/CD pipelines (GitHub Actions, GitLab CI) without third-party compute agents.
* **[Terrateam (terrateamio/terrateam)](https://github.com/terrateamio/terrateam)** [![GitHub_Stars](https://img.shields.io/github/stars/terrateamio/terrateam?style=social&color=white)](https://github.com/terrateamio/terrateam/stargazers) - Open-source GitOps CI/CD engine for Terraform and OpenTofu with RBAC, drift detection, plan locks, and parallel execution.
* **[Otf (leg100/otf)](https://github.com/leg100/otf)** [![GitHub_Stars](https://img.shields.io/github/stars/leg100/otf?style=social&color=white)](https://github.com/leg100/otf/stargazers) - Self-hosted open-source alternative to Terraform Cloud implementing the TFC API, remote state management, and web dashboard.

### ☸️ Kubernetes-Native Cloud Control Planes & GitOps

* **[Argo CD (argoproj/argo-cd)](https://github.com/argoproj/argo-cd)** [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-cd?style=social&color=white)](https://github.com/argoproj/argo-cd/stargazers) - Declarative GitOps continuous delivery tool for Kubernetes, automating deployment syncs and cluster health monitoring.
* **[Crossplane (crossplane/crossplane)](https://github.com/crossplane/crossplane)** [![GitHub_Stars](https://img.shields.io/github/stars/crossplane/crossplane?style=social&color=white)](https://github.com/crossplane/crossplane/stargazers) - CNCF open-source control plane framework turning Kubernetes clusters into universal cloud orchestrators across AWS, GCP, and Azure.
* **[Flux CD (fluxcd/flux2)](https://github.com/fluxcd/flux2)** [![GitHub_Stars](https://img.shields.io/github/stars/fluxcd/flux2?style=social&color=white)](https://github.com/fluxcd/flux2/stargazers) - CNCF graduated continuous delivery toolkit for Kubernetes with deep GitOps sync, Kustomize, and Helm controllers.
* **[KubeVela (kubevela/kubevela)](https://github.com/kubevela/kubevela)** [![GitHub_Stars](https://img.shields.io/github/stars/kubevela/kubevela?style=social&color=white)](https://github.com/kubevela/kubevela/stargazers) - Modern application delivery and multi-cloud orchestration control plane built on the Open Application Model (OAM).
* **[Cluster API (kubernetes-sigs/cluster-api)](https://github.com/kubernetes-sigs/cluster-api)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes-sigs/cluster-api?style=social&color=white)](https://github.com/kubernetes-sigs/cluster-api/stargazers) - Declarative Kubernetes sub-project providing cluster lifecycle management and infrastructure provisioning across multiple clouds.

### ⚙️ Configuration Management & Immutable Image Builders

* **[Ansible (ansible/ansible)](https://github.com/ansible/ansible)** [![GitHub_Stars](https://img.shields.io/github/stars/ansible/ansible?style=social&color=white)](https://github.com/ansible/ansible/stargazers) - Radically simple agentless IT automation, configuration management, and application lifecycle deployment engine.
* **[Nixpkgs (NixOS/nixpkgs)](https://github.com/NixOS/nixpkgs)** [![GitHub_Stars](https://img.shields.io/github/stars/NixOS/nixpkgs?style=social&color=white)](https://github.com/NixOS/nixpkgs/stargazers) - The official collection of packages and declarative operating system configurations for Nix and NixOS.
* **[Packer (hashicorp/packer)](https://github.com/hashicorp/packer)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/packer?style=social&color=white)](https://github.com/hashicorp/packer/stargazers) - Automated multi-platform immutable machine image creator for AWS AMIs, Docker images, Azure, VMware, and Proxmox.
* **[Salt (saltstack/salt)](https://github.com/saltstack/salt)** [![GitHub_Stars](https://img.shields.io/github/stars/saltstack/salt?style=social&color=white)](https://github.com/saltstack/salt/stargazers) - High-speed, event-driven infrastructure automation and remote execution framework.
* **[Semaphore UI (semaphoreui/semaphore)](https://github.com/semaphoreui/semaphore)** [![GitHub_Stars](https://img.shields.io/github/stars/semaphoreui/semaphore?style=social&color=white)](https://github.com/semaphoreui/semaphore/stargazers) - Modern open-source web UI and orchestration engine for Ansible, OpenTofu, Terraform, and Bash automation.
* **[pyinfra (pyinfra-dev/pyinfra)](https://github.com/pyinfra-dev/pyinfra)** [![GitHub_Stars](https://img.shields.io/github/stars/pyinfra-dev/pyinfra?style=social&color=white)](https://github.com/pyinfra-dev/pyinfra/stargazers) - Lightning-fast Python-native infrastructure automation and ad-hoc orchestration engine.

### 🛡️ Policy-as-Code, Drift Detection & Cloud Security Scanners

* **[Trivy (aquasecurity/trivy)](https://github.com/aquasecurity/trivy)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers) - Comprehensive all-in-one security scanner detecting misconfigurations in Terraform, CloudFormation, Kubernetes, and container images.
* **[Infracost (infracost/infracost)](https://github.com/infracost/infracost)** [![GitHub_Stars](https://img.shields.io/github/stars/infracost/infracost?style=social&color=white)](https://github.com/infracost/infracost/stargazers) - Real-time cloud cost estimates for Terraform and OpenTofu pull requests, preventing cloud budget surprises.
* **[Open Policy Agent (open-policy-agent/opa)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) - Flexible, general-purpose policy engine providing declarative Rego policy-as-code guardrails across cloud stacks.
* **[Checkov (bridgecrewio/checkov)](https://github.com/bridgecrewio/checkov)** [![GitHub_Stars](https://img.shields.io/github/stars/bridgecrewio/checkov?style=social&color=white)](https://github.com/bridgecrewio/checkov/stargazers) - Static code analysis security tool for Terraform, OpenTofu, CloudFormation, Helm, and ARM templates.
* **[Conftest (open-policy-agent/conftest)](https://github.com/open-policy-agent/conftest)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/conftest?style=social&color=white)](https://github.com/open-policy-agent/conftest/stargazers) - Utility using Open Policy Agent Rego syntax to write tests against structured configuration data.
* **[Driftctl (snyk/driftctl)](https://github.com/snyk/driftctl)** [![GitHub_Stars](https://img.shields.io/github/stars/snyk/driftctl?style=social&color=white)](https://github.com/snyk/driftctl/stargazers) - Specialized CLI measuring, tracking, and alerting on discrepancies between IaC state and actual cloud resources.

### 🌐 Developer Platforms, Environments & Kubernetes Add-ons

* **[Vagrant (hashicorp/vagrant)](https://github.com/hashicorp/vagrant)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/vagrant?style=social&color=white)](https://github.com/hashicorp/vagrant/stargazers) - Tool for building and distributing reproducible local virtual development environments.
* **[Skaffold (GoogleContainerTools/skaffold)](https://github.com/GoogleContainerTools/skaffold)** [![GitHub_Stars](https://img.shields.io/github/stars/GoogleContainerTools/skaffold?style=social&color=white)](https://github.com/GoogleContainerTools/skaffold/stargazers) - Easy and repeatable continuous development tool for Kubernetes applications.
* **[vcluster (loft-sh/vcluster)](https://github.com/loft-sh/vcluster)** [![GitHub_Stars](https://img.shields.io/github/stars/loft-sh/vcluster?style=social&color=white)](https://github.com/loft-sh/vcluster/stargazers) - Create fully functional, lightweight, virtual Kubernetes clusters inside regular namespaces.
* **[External Secrets Operator (external-secrets/external-secrets)](https://github.com/external-secrets/external-secrets)** [![GitHub_Stars](https://img.shields.io/github/stars/external-secrets/external-secrets?style=social&color=white)](https://github.com/external-secrets/external-secrets/stargazers) - Kubernetes operator integrating external secret management systems (AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager).
* **[Inframap (cycloidio/inframap)](https://github.com/cycloidio/inframap)** [![GitHub_Stars](https://img.shields.io/github/stars/cycloidio/inframap?style=social&color=white)](https://github.com/cycloidio/inframap/stargazers) - Read your Terraform HCL or state file and generate a visual architecture graph of your cloud infrastructure.
* **[Plural (pluralsh/plural)](https://github.com/pluralsh/plural)** [![GitHub_Stars](https://img.shields.io/github/stars/pluralsh/plural?style=social&color=white)](https://github.com/pluralsh/plural/stargazers) - Unified application deployment and Kubernetes fleet management platform running on any cloud.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Infrastructure-As-Code-Cloud-Orchestration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Infrastructure-As-Code-Cloud-Orchestration&type=date&legend=top-left)

---

## 💖 Support & Community

Thank you so much for exploring this collection! Maintaining a comprehensive and up-to-date directory of cloud automation ecosystems is made possible by developers and cloud architects like you.

If you find this repository helpful, please consider supporting the project:
- ⭐ **Star** this repository on GitHub to help others discover it.
- 🍴 **Fork** and contribute new tools or improve existing resources.
- 📢 **Share** with your DevOps, SRE, and Cloud Engineering teams.
- ☕ **Buy me a coffee / Sponsor**: Support ongoing maintenance on the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007).

Join our community discussions on [Discord](https://discord.gg/jc4xtF58Ve) to connect with fellow cloud engineers and contribute to upcoming releases!

---

## 🤝 Contributing

Contributions are always welcome! Feel free to open a Pull Request to add more open-source Infrastructure as Code engines, TACOS orchestrators, GitOps tools, or policy scanners.

1. Fork the repository.
2. Ensure your proposed tool fits into one of the established categories.
3. Add the project with its GitHub repository link, Stars_Badge, and concise description.
4. Submit a Pull Request.
