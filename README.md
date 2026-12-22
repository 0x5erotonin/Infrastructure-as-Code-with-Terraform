# Azure Lab 04 - Infrastructure as Code with Terraform

![Terraform](https://img.shields.io/badge/Terraform-azurerm%20~%3E%203.0-7B42BC?logo=terraform&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-Cloud%20Shell-0078D4?logo=microsoftazure&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-orange)
![Time](https://img.shields.io/badge/Time-~45%20min-lightgrey)

Describe Azure infrastructure in a text file and let Terraform build it. This lab deploys a resource group, a virtual network, and a subnet with `init`, `plan`, and `apply`, adds a network security group to the running environment while Terraform changes only the new resource, and removes everything with one `destroy`. All commands run in Azure Cloud Shell, so nothing is installed locally.

---

## Video walkthrough

[![Watch the walkthrough](https://img.shields.io/badge/Watch%20the%20walkthrough-Loom-625DF5?style=for-the-badge&logo=loom&logoColor=white)](https://www.loom.com/share/e45ba1ae958c4d229ebc16e9ced21961) <-- Click Here!

---

## Table of contents

- [Video walkthrough](#video-walkthrough)
- [What this lab shows](#what-this-lab-shows)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Quick start (Cloud Shell)](#quick-start-cloud-shell)
- [Validation](#validation)
- [Security review](#security-review)
- [Clean up](#clean-up)
- [Lessons learned](#lessons-learned)
- [Next steps](#next-steps)

---

## What this lab shows

| Skill | How it shows up here |
|---|---|
| Declarative infrastructure | `main.tf` states the desired end result. Terraform works out the steps. |
| The Terraform workflow | `init`, `plan`, `apply`, and `destroy` in the correct order, with plan reviewed before every apply |
| Dependency resolution | Resource references make Terraform create the resource group, then the VNet, then the subnet |
| Incremental change | Adding an NSG produces `Plan: 1 to add, 0 to change, 0 to destroy` and leaves existing resources untouched |
| State management | `terraform.tfstate` is Terraform's record of what exists, and why it must be protected |
| Input validation | A validated `yourname` variable replaces hand-editing resource names |
| Provider version control | `azurerm ~> 3.0` plus a committed `.terraform.lock.hcl` |
| Clean teardown | `terraform destroy` removes all tracked resources in dependency order |

---

## Architecture

### Deployed environment

![Lab 04 architecture diagram](docs/images/architecture-diagram.png)

### Terraform workflow

```mermaid
flowchart LR
    cfg["main.tf<br/>desired state"] --> init["terraform init<br/>download provider"]
    init --> plan["terraform plan<br/>read-only preview"]
    plan --> review{"Plan looks<br/>correct?"}
    review -- "no" --> cfg
    review -- "yes" --> apply["terraform apply<br/>type yes"]
    apply --> azure["Azure resources"]
    apply --> state[("terraform.tfstate")]
    state --> plan
    state --> destroy["terraform destroy<br/>type yes"]
    destroy --> gone["Resources removed"]
```

### Resource dependencies

```mermaid
flowchart TB
    rg["azurerm_resource_group.rg<br/>rg-lab04-tf-yourname"] --> vnet["azurerm_virtual_network.vnet<br/>vnet-terraform, 10.0.0.0/16"]
    vnet --> subnet["azurerm_subnet.subnet<br/>snet-backend, 10.0.1.0/24"]
    rg --> nsg["azurerm_network_security_group.nsg<br/>nsg-web (Phase 5)"]
    subnet -.-> assoc["azurerm_subnet_network_security_group_association<br/>(optional extension)"]
    nsg -.-> assoc
```

### What each phase changes

| Phase | Command | Expected plan or result |
|---|---|---|
| 3 | `terraform plan` | `Plan: 3 to add, 0 to change, 0 to destroy.` |
| 3 | `terraform apply` | `Apply complete! Resources: 3 added, 0 changed, 0 destroyed.` |
| 5 | `terraform plan` | `Plan: 1 to add, 0 to change, 0 to destroy.` |
| 5 | `terraform apply` | `Apply complete! Resources: 1 added, 0 changed, 0 destroyed.` |
| 6 | `terraform destroy` | `Plan: 0 to add, 0 to change, 4 to destroy.` then `Destroy complete! Resources: 4 destroyed.` |

---

## Repository layout

```
azure-lab-04-terraform-iac/
├── README.md                          # You are here
├── terraform/
│   ├── main.tf                        # Provider, variables, resource group, VNet, subnet
│   ├── terraform.tfvars.example       # Copy to terraform.tfvars and set your name
│   └── additions/
│       ├── nsg.tf                     # Phase 5: add the NSG
│       └── nsg-association.tf         # Optional: attach the NSG to the subnet
├── docs/
│   ├── lab-guide.md                   # Step-by-step, verification, troubleshooting, knowledge check
│   ├── security-review.md             # Attack surface, threat table, hardening checklist
│   ├── images/                        # Architecture diagram (PNG and SVG)
│   └── screenshots/                   # Screenshots from my run of the lab
└── scripts/
    └── validate.sh                    # Checks deployed resources with the Azure CLI
```

---

## Quick start (Cloud Shell)

**Prerequisites:** an Azure subscription and access to [portal.azure.com](https://portal.azure.com). Open **Cloud Shell** (the `>_` icon in the portal toolbar) and select **Bash**. Terraform is preinstalled.

```bash
git clone https://github.com/0x5erotonin/azure-lab-04-terraform-iac.git
cd azure-lab-04-terraform-iac/terraform

cp terraform.tfvars.example terraform.tfvars
nano terraform.tfvars            # set yourname (lowercase letters and numbers)

terraform init
terraform plan                   # expect: 3 to add
terraform apply                  # type yes

cp additions/nsg.tf .            # Phase 5
terraform plan                   # expect: 1 to add
terraform apply                  # type yes

terraform destroy                # type yes, expect: 4 destroyed
```

The lab guide also covers typing `main.tf` by hand in the Cloud Shell editor. See **[docs/lab-guide.md](docs/lab-guide.md)** for each step, expected output, and troubleshooting.

---

## Validation

```bash
cd ..                            # repository root
NAME="yourname" ./scripts/validate.sh base       # after Phase 3
NAME="yourname" ./scripts/validate.sh nsg        # after Phase 5
NAME="yourname" ./scripts/validate.sh destroyed  # after Phase 6
```

| Check | Expected result |
|---|---|
| Resource group `rg-lab04-tf-yourname` | Exists in East US |
| `vnet-terraform` address space | `10.0.0.0/16` |
| `snet-backend` address prefix | `10.0.1.0/24` |
| `nsg-web` (after Phase 5) | Exists |
| `terraform plan` immediately after `apply` | `No changes. Your infrastructure matches the configuration.` |
| After `destroy` | Resource group no longer exists |

<!-- ![terraform plan output](docs/screenshots/terraform-plan.png) -->
<!-- ![Resource group in the portal](docs/screenshots/resource-group.png) -->

---

## Security review

The full write-up is in **[docs/security-review.md](docs/security-review.md)**. Summary:

**Configured in this lab**
- Provider pinned to the 3.x series with a lock file for reproducible installs
- Input validation on `yourname`
- State, variable files, and plans excluded from version control
- Changes reviewed with `plan` before `apply`, and cleanup through `destroy`

**Accepted risk for a lab**
- State is stored locally in Cloud Shell's file share
- Terraform runs with the signed-in user's full permissions
- `apply` runs manually, with no approval step or audit trail beyond the Activity Log
- The NSG has no rules and is not attached to the subnet

**Production changes:** remote state in Azure Storage with locking, encryption, versioning, and RBAC; a CI pipeline using OIDC with a least-privilege identity and an approval gate on apply; policy and security scanning on every plan; and resource locks on important resources.

---

## Clean up

```bash
cd azure-lab-04-terraform-iac/terraform
terraform destroy
```

Use `terraform destroy` rather than deleting the resource group in the portal. Destroy removes everything the state file tracks in dependency order and keeps state and Azure in sync.

---

## Lessons learned

- **Terraform describes the result, not the steps.** Dependencies come from references such as `azurerm_resource_group.rg.name`, so build order is automatic.
- **Plan is the safety net.** The plan after adding the NSG showed one resource to add and nothing else, because Terraform compares the configuration with the state file.
- **The state file is Terraform's memory.** Deleting or losing it makes Terraform forget what it built. It can also contain sensitive values, so it must not be committed to Git.
- **`~> 3.0` means 3.0 or later within the 3.x series.** It blocks 4.0, which changes provider requirements such as the mandatory `subscription_id`.
- **An NSG does nothing until it is associated.** The Phase 5 NSG is not attached to the subnet. The optional extension shows the association resource.
- **Manual changes cause drift.** Changing a resource in the portal is detected on the next `plan`, which proposes to bring it back to the configuration.
- **Confirmation requires the full word `yes`.** This is a deliberate guard against accidental apply and destroy.

---

## Next steps

- [ ] Move state to an Azure Storage backend with locking and versioning
- [ ] Run `terraform fmt`, `terraform validate`, and a security scanner in a GitHub Actions pipeline
- [ ] Authenticate the pipeline with OIDC federated credentials instead of stored secrets
- [ ] Add NSG rules and attach the NSG to the subnet
- [ ] Refactor into modules and add separate dev and prod environments

---

**Author:** Blayqe Forbes · [LinkedIn](https://www.linkedin.com/in/bforbes07/) · [GitHub](https://github.com/0x5erotonin)
