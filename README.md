# Awesome-Infrastructure-As-Code-Cloud-Orchestration

# Awesome-Infrastructure-As-Code-Cloud-Orchestration

Top Infrastructure As Code Cloud Orchestration (Opensource) 🌟 Star if you like it! 🌟

A curated list of top Infrastructure as Code (IaC) engines, cloud orchestration platforms, TACOS (Terraform Automation & Collaboration Software), configuration management tools, and GitOps controllers—featuring commercial SaaS/Hosted platforms alongside their open-source equivalents.

---

## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source Equivalents & Tools](#open-source-equivalents--tools)
  - [Core Infrastructure as Code (IaC) Provisioning Engines](#core-infrastructure-as-code-iac-provisioning-engines)
  - [Self-Hosted TACOS & IaC CI/CD Orchestrators](#self-hosted-tacos--iac-cicd-orchestrators)
  - [Kubernetes-Native Cloud Control Planes & GitOps](#kubernetes-native-cloud-control-planes--gitops)
  - [Configuration Management & Immutable Image Builders](#configuration-management--immutable-image-builders)
  - [Policy-as-Code, Drift Detection & Security Scanners](#policy-as-code-drift-detection--security-scanners)
- [Contributing](#contributing)

---

## SaaS/Hosted Platforms

Commercial, managed cloud-hosted IaC automation platforms, vendor-native cloud deployment services, and enterprise release orchestrators.

* **[HCP Terraform (Terraform Cloud)](https://hashicorp.com)** - HashiCorp's managed SaaS platform providing remote state management, private module registries, policy enforcement, and team workflows.
* **[Pulumi Cloud (Pulumi Service)](https://pulumi.com)** - Managed SaaS backend for Pulumi offering state locking, secrets encryption, deployment workflows, and AI infrastructure insights.
* **[Spacelift](https://spacelift.io)** - Commercial specialized CI/CD and orchestration platform for OpenTofu, Terraform, Pulumi, CloudFormation, Ansible, and Kubernetes.
* **[env0](https://env0.com)** - Cloud-based Infrastructure-as-Code automation and governance platform featuring cost estimation, RBAC, and self-service environments.
* **[Scalr](https://scalr.com)** - Enterprise remote operations backend and hierarchical governance platform for Terraform and OpenTofu.
* **[AWS CloudFormation & AWS CDK Cloud](https://amazon.com)** - Amazon's native managed service for modeling and provisioning AWS and third-party resources via declarative templates.
* **[Azure Resource Manager (ARM) & Bicep](https://microsoft.com)** - Microsoft's native deployment and management service for provisioning Azure infrastructure resources.
* **[Google Cloud Infrastructure Manager (Deployment Manager)](https://google.com)** - Managed Google Cloud service automating the deployment and lifecycle of GCP resources using Terraform/declarative configs.
* **[Octopus Deploy](https://octopus.com)** - Commercial deployment automation and release orchestration server supporting multi-cloud, Kubernetes, and IaC runbooks.
* **[HashiCorp Cloud Platform (HCP)](https://hashicorp.com)** - Fully managed cloud infrastructure platform offering hosted Vault, Consul, Packer, Waypoint, and Terraform workflows.

---

## Open-Source Equivalents & Tools

Free and open-source software (FOSS) IaC engines, self-hosted TACOS orchestration servers, Kubernetes control planes, configuration management tools, and policy scanners.

### Core Infrastructure as Code (IaC) Provisioning Engines

* **[OpenTofu](https://github.com)** - The Linux Foundation-backed, truly open-source fork of Terraform providing full backward compatibility, state encryption, and community-driven evolution.
* **[Pulumi (Open-Source CLI & SDKs)](https://github.com)** - Open-source infrastructure as code platform allowing developers to define cloud resources in TypeScript, Python, Go, C#, Java, and YAML.
* **[Terraform (MPL / BSL Core CLI)](https://github.com)** - Declarative infrastructure provisioning engine enabling safe, predictable creation and modification of cloud resources.
* **[SST (Serverless Stack) / Ion](https://github.com)** - Open-source framework powered by Pulumi and Terraform providers for defining full-stack cloud infrastructure in TypeScript.
* **[cdktf (Cloud Development Kit for Terraform)](https://github.com-cdk)** - Open-source framework allowing you to define Terraform infrastructure using familiar programming languages.
* **[Winglang](https://github.com)** - Open-source cloud-oriented programming language unifying infrastructure and application code into a single compilation target.

### Self-Hosted TACOS & IaC CI/CD Orchestrators

* **[Henge (alisson-anjos)](https://github.com)** - Open-source Infrastructure as Code orchestration and cloud provisioning tool designed for streamlined infrastructure workflows.
* **[Atlantis](https://github.com)** - Self-hosted open-source pull-request automation server for Terraform and OpenTofu enabling collaborative plan/apply workflows in Git.
* **[Digger](https://github.com)** - Open-source IaC orchestration tool that runs Terraform and OpenTofu directly inside your existing CI/CD (GitHub Actions, GitLab CI) without extra compute runners.
* **[Terrateam](https://github.com)** - Open-source GitOps CI/CD orchestration platform for Terraform and OpenTofu with RBAC, drift detection, and parallel runs.
* **[Terragrunt](https://github.com)** - Thin open-source wrapper providing extra tools for keeping OpenTofu/Terraform configurations DRY, managing remote state, and orchestrating multi-module dependencies.
* **[Otf (Open Terraform Framework)](https://github.com)** - Self-hosted, open-source alternative to Terraform Cloud implementing the TFC API, remote state, and web UI.

### Kubernetes-Native Cloud Control Planes & GitOps

* **[Crossplane](https://github.com)** - CNCF open-source control plane framework turning Kubernetes into a universal cloud orchestrator for AWS, GCP, Azure, and on-prem APIs.
* **[Argo CD](https://github.com)** - Declarative, GitOps continuous delivery tool for Kubernetes automating application and infrastructure synchronization.
* **[Flux CD](https://github.com)** - Open and extensible continuous delivery solution for Kubernetes powered by GitOps Toolkit controllers and Terraform/Tofu controller integrations.
* **[Cluster API (CAPI)](https://github.com)** - Kubernetes sub-project providing declarative, Kubernetes-style APIs to automate cluster creation, configuration, and lifecycle across clouds.
* **[KubeVela](https://github.com)** - Modern open-source application delivery and cloud orchestration platform built on Open Application Model (OAM) and Kubernetes.

### Configuration Management & Immutable Image Builders

* **[Ansible](https://github.com)** - Agentless open-source IT automation, configuration management, and application deployment platform using human-readable YAML playbooks.
* **[Semaphore UI](https://github.com)** - Modern, open-source web interface and orchestration server for Ansible, OpenTofu, Terraform, Pulumi, and Bash scripts.
* **[Packer](https://github.com)** - Open-source tool for creating identical machine images (AMIs, Docker, VMware, Proxmox) for multiple platforms from a single source configuration.
* **[Nix / NixOS & Colmena](https://github.com)** - Purely functional package manager and declarative OS configuration system enabling reproducible server deployments.
* **[Salt (SaltStack)](https://github.com)** - High-speed, event-driven open-source infrastructure automation and remote execution engine.
* **[pyinfra](https://github.com)** - Fast, open-source Python-based infrastructure automation tool capable of ad-hoc command execution and declarative state management.

### Policy-as-Code, Drift Detection & Security Scanners

* **[Open Policy Agent (OPA) & Conftest](https://github.com)** - General-purpose open-source policy engine enabling unified policy-as-code validation across Terraform plans, Kubernetes manifests, and CI/CD.
* **[Checkov](https://github.com)** - Static code analysis tool for scanning Terraform, OpenTofu, CloudFormation, Kubernetes, and Helm for cloud misconfigurations.
* **[Trivy (IaC Misconfiguration Scanner)](https://github.com)** - Fast, comprehensive open-source security scanner detecting misconfigurations and compliance issues across IaC repositories.
* **[Driftctl](https://github.com)** - Open-source command-line tool that tracks, analyzes, and alerts on infrastructure drift outside of your IaC state.
* **[Infracost (Open-Source CLI)](https://github.com)** - Open-source cloud cost estimation tool showing real-time cost diffs for Terraform and OpenTofu pull requests.

---

## Contributing

Contributions are welcome! Feel free to open a Pull Request to add more open-source Infrastructure as Code engines, TACOS orchestrators, GitOps tools, or policy scanners.

1. Fork the repository.
2. Add your project under the appropriate category with a concise description.
3. Submit a Pull Request.
