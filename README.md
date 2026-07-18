## Abdullah Alhabli

Salesforce Architect focused on AgentOps and platform engineering. I build Salesforce systems professionally and run a bare-metal Kubernetes lab to work through the infrastructure and agent-operations problems that managed platforms abstract away.

[alhabli.com](https://alhabli.com)

### Current work

**[tokenzempic](https://github.com/aalhabli/tokenzempic)** — *Put your agent on a zero token diet.* An `sf` CLI plugin that reads Agentforce session traces, finds what the agent does repeatedly, and opens a PR that replaces the repeats with plain Apex and Flows — backed by parity tests that replay real sessions. Structured-trigger agents drop to zero tokens after conversion; conversational agents cut roughly 90%. Runs entirely on your machine; session logs never leave your infrastructure.

**[iac-kubernetes-homelab](https://github.com/aalhabli/iac-kubernetes-homelab)** — A GitOps homelab built from bare metal up. Proxmox provisions the hosts, OpenTofu and Ansible declare the infrastructure, k3s runs the cluster, and ArgoCD reconciles state from Git. It doubles as a testbed for AgentOps patterns and custom Salesforce application development.

**P2P riba-free lending platform** *(in development)* — A peer-to-peer lending platform that settles over the Lightning Network and is structured around interest-free financing. Loans bind to verified government identity, and the system tracks borrower reputation across repayment history.

### Stack

![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![OpenTofu](https://img.shields.io/badge/OpenTofu-FFDA18?style=flat-square&logo=opentofu&logoColor=black)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Bitcoin](https://img.shields.io/badge/Bitcoin-F7931A?style=flat-square&logo=bitcoin&logoColor=white)
