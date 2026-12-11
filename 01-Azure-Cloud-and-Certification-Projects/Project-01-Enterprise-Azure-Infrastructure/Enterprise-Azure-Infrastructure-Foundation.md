# Enterprise Azure Infrastructure Foundation

> **Portfolio project:** Azure network design, identity and access governance, security policy assessment, resource organization, and cost controls  
> **Certification alignment:** AZ-900 – Azure Networking, Security and Governance, and Cost Management  
> **Environment:** Azure subscription 1 · Canada East  
> **Resource group:** `rg-azure-certification-labs`  
> **Implementation status:** Core configuration and portal inspections completed  
> **Evidence:** Consolidated project evidence PDF to be added separately under `Lab-Evidence/`

---

## Executive summary

This project establishes the foundational controls for a small Azure learning environment. It brings together four operational areas that are often managed separately in real cloud environments:

1. **Network foundation** – a virtual network segmented into web and management subnets, with a subnet-level Network Security Group (NSG) controlling inbound traffic.
2. **Identity and access** – Microsoft Entra ID inspection and a dedicated security group for lab users, alongside review of Azure role-based access control (RBAC).
3. **Governance and security posture** – inspection of the subscription's Azure Security Center default initiative, review of compliance findings, resource locks, and consistent resource tags.
4. **Cost visibility and budget control** – review of actual costs and creation of a monthly resource-group budget.

The work was carried out through the Azure Portal. Existing resources were inspected before changes were made. The project deliberately distinguishes between settings that were configured, settings that were only reviewed, and controls that still require additional validation. No compliance remediation or production security changes were performed as part of this learning exercise.

## 1. Objectives

The project was designed to demonstrate the ability to:

- Design a basic Azure virtual network and divide its address space into subnets.
- Associate an NSG with a subnet and interpret inbound and outbound security rules.
- Inspect Microsoft Entra ID users, groups, authentication methods and directory roles.
- Create and validate a security group for lab access management.
- Explain Azure RBAC roles, scopes, inherited access and the principle of least privilege.
- Inspect Azure Policy compliance and understand the difference between compliant and non-compliant resources.
- Review resource locks and apply meaningful tags for resource organization.
- Review Cost Analysis and create a monthly budget for a resource group.
- Identify implementation boundaries and follow-up actions without claiming unperformed tests.

## 2. Architecture overview

```mermaid
flowchart TB
    SUB[Azure subscription 1]
    RG[Resource group: rg-azure-certification-labs]
    VNET[VNet: vnet-azcert-lab\n10.10.0.0/16 · Canada East]
    WEB[Web subnet\n10.10.1.0/24]
    MGMT[Management subnet\n10.10.2.0/24]
    NSG[NSG: nsg-web\nAssociated with web subnet]
    ENTRA[Microsoft Entra ID\nDefault Directory]
    GROUP[Security group\nSG-Azure-Lab-Users]
    POLICY[Azure Policy\nASC Default initiative]
    BUDGET[Monthly resource-group budget\nCA$20]
    COST[Cost Analysis]

    SUB --> RG
    RG --> VNET
    VNET --> WEB
    VNET --> MGMT
    WEB --- NSG
    SUB --> POLICY
    SUB --> ENTRA
    ENTRA --> GROUP
    RG --> BUDGET
    RG --> COST
```

The diagram represents the logical relationship between the controls reviewed or configured in this project. It does not imply that the existing Windows Server VM is connected to the new lab VNet.

## 3. Environment and resource inventory

| Component | Name / configuration | Observed state |
|---|---|---|
| Resource group | `rg-azure-certification-labs` | Existing project scope |
| Region | Canada East | Used for the VNet and lab resources |
| Virtual network | `vnet-azcert-lab` | Address space `10.10.0.0/16` |
| Web subnet | `snet-web` | `10.10.1.0/24` |
| Management subnet | `snet-management` | `10.10.2.0/24` |
| Network security group | `nsg-web` | Associated with `snet-web` |
| Entra security group | `SG-Azure-Lab-Users` | Assigned membership; one member verified |
| Policy initiative | `ASC Default` | Assigned at subscription scope |
| Resource locks | Resource-group scope | No locks present at time of inspection |
| Resource-group tags | `Environment=Learning`, `Project=Azure-Certification-Labs` | Applied |
| Budget | `budget-azure-lab-monthly` | Monthly, CA$20.00 |

## 4. Network foundation

### 4.1 Virtual network and subnet design

A dedicated virtual network was inspected and configured with a private IPv4 address space. The address range is divided into two subnets to demonstrate logical separation of workload and management traffic.

| Network element | Address range | Purpose |
|---|---|---|
| VNet `vnet-azcert-lab` | `10.10.0.0/16` | Private network boundary for the lab |
| `snet-web` | `10.10.1.0/24` | Intended web workload subnet |
| `snet-management` | `10.10.2.0/24` | Intended management subnet |

Azure-provided DNS was selected. The subnet inventory showed two subnets. The management subnet did not have an NSG associated during the recorded inspection.

### 4.2 Network Security Group

The NSG `nsg-web` was associated with `snet-web`. The following custom inbound rules were present:

| Priority | Rule | Protocol | Destination port | Source | Action |
|---:|---|---|---:|---|---|
| 100 | `Allow-HTTP-Inbound` | TCP | 80 | Any | Allow |
| 110 | `Allow-HTTPS-Inbound` | TCP | 443 | Any | Allow |
| 200 | `Deny-RDP-Inbound` | TCP | 3389 | Any | Deny |

The default inbound rules were also inspected. They include the standard virtual-network and Azure Load Balancer allowances, followed by the default deny-inbound rule. The default outbound rules included virtual-network and internet allowances followed by the default deny-all-outbound rule.

**Security interpretation:** the custom rules permit web traffic and explicitly deny inbound RDP at this subnet boundary. NSG rules are evaluated by priority, with lower numerical values evaluated first. A subnet-level NSG affects network interfaces attached to resources in that subnet.

### 4.3 Network validation boundary

The VNet and NSG configuration was inspected in the portal and the NSG association was verified. A live VM-to-VM or internet traffic test was not completed. The existing Windows Server lab VM was in a different network, with a private IP in the `172.16.0.0/16` range, and was not attached to `vnet-azcert-lab`.

Therefore, this project records the network configuration as **configured and portal-verified**, not as end-to-end connectivity-tested.

## 5. Identity and access foundation

### 5.1 Microsoft Entra ID inspection

The Default Directory was inspected in Microsoft Entra ID. The tenant overview showed Microsoft Entra ID Free. The lab account was shown as a Member user and had the Global Administrator directory role directly assigned.

Authentication-method policy settings were reviewed, including Microsoft Authenticator, passkeys (FIDO2), Temporary Access Pass and Software OATH. The portal showed Microsoft Authenticator and passkey methods enabled for all users, with the displayed number-matching and passkey configuration options reviewed. These observations describe the tenant settings visible during the lab; they are not a recommendation to use identical tenant-wide settings in production.

### 5.2 Security group

A security group was created to demonstrate group-based identity organization:

| Property | Value |
|---|---|
| Group name | `SG-Azure-Lab-Users` |
| Group type | Security |
| Membership type | Assigned |
| Membership | One user |
| Owners | Zero shown during inspection |

The Members page was revisited and confirmed one direct member. No Azure resource permissions were assigned to this group during the exercise.

### 5.3 Azure RBAC and least privilege

The subscription's Access Control (IAM) page was inspected. The lab account was shown with the **Owner** role at subscription scope. The role assignment is inherited by resources and resource groups beneath that scope.

The Reader and Virtual Machine Contributor role definitions were reviewed to understand their permission boundaries:

- **Reader** provides visibility into resources but does not grant permission to make changes.
- **Virtual Machine Contributor** allows management of virtual machines, but does not by itself grant unrestricted control over every Azure resource.
- **Owner** includes broad management access and the ability to grant access to others.

The role assignment workflow was explored at resource-group scope, including inherited access. No additional role assignment was created. This was intentional: the lab focused on understanding scopes and least privilege without unnecessarily changing effective permissions.

## 6. Governance and security posture

### 6.1 Azure Policy and compliance assessment

The Policy Compliance view showed an automatically assigned initiative named `ASC Default` at subscription scope. Its definition was the Microsoft cloud security benchmark.

At the time of the recorded inspection, the compliance overview displayed:

- **Overall resource compliance:** 56% (5 of 9 resources).
- **Resources by compliance state:** 5 compliant and 4 non-compliant.
- **Non-compliant policies:** 37 out of 216.

The initiative's Resource Compliance view was opened for the existing Windows Server VM `vm-windows-server-lab01`. The portal showed 14 non-compliant policies out of 128 for that resource. Examples visible included recommendations relating to just-in-time network access, threat findings, system updates, vulnerability assessment, Azure Backup and Windows Defender Exploit Guard.

A banner also indicated that one policy could not report compliance because prerequisites for Azure Machine Configuration were missing, and referenced the prerequisite Machine Configuration initiative.

**Important interpretation:** a non-compliant result is a policy assessment finding, not proof that a resource is unavailable or that a configuration change has already been made. Some policies use audit-style effects such as `Audit` or `AuditIfNotExists`. Findings were reviewed for learning purposes; no remediation task, exemption or policy-assignment change was performed.

### 6.2 Resource locks

The Locks blade for `rg-azure-certification-labs` showed **no resource locks** at the time of inspection.

Azure resource locks provide an additional protection layer:
- `CanNotDelete` prevents deletion while allowing permitted updates.
- `ReadOnly` prevents supported write and delete operations.

No lock was added during this project, avoiding the risk of blocking later lab operations.

### 6.3 Resource tags

The resource group was tagged with:

| Tag | Value |
|---|---|
| `Environment` | `Learning` |
| `Project` | `Azure-Certification-Labs` |

The VNet and NSG also displayed the following project-related tags during inspection:

| Tag | Value |
|---|---|
| `Owner` | `Lab-Administrator` |
| `Purpose` | `Networking-Practice` |

Tags support organization, filtering, reporting and cost analysis. Tags applied to a resource group do not automatically propagate to existing child resources unless a separate inheritance mechanism is configured.

## 7. Cost management and budget control

### 7.1 Cost Analysis

Cost Analysis was opened at resource-group scope for December 2026. The portal displayed actual cost as **less than CA$0.01** at the time of inspection. The breakdown showed Storage at less than CA$0.01 and Bandwidth at CA$0.00. Forecasting was unavailable in the view.

These figures are a point-in-time observation, not a guarantee of future cost. Cost data can be delayed and may change as usage is processed.

### 7.2 Monthly budget

A resource-group budget was successfully created:

| Property | Value |
|---|---|
| Budget name | `budget-azure-lab-monthly` |
| Scope | `rg-azure-certification-labs` |
| Reset period | Monthly |
| Budget amount | CA$20.00 |
| Creation date | 1 December 2026 |
| Expiration date | 30 November 2028 |

The budget provides a spending threshold for monitoring the selected resource group. A budget is a monitoring and notification control; it does not automatically stop resources or prevent charges when the threshold is reached.

The separate Cost Alerts (preview) / Alert Rules view showed no alert rules at the time of inspection. Budget notification thresholds and recipient configuration should be rechecked in the budget's details before relying on email notifications.

### 7.3 Cost-control practices

For continued lab work:

- Stop or deallocate compute resources when they are not required.
- Delete temporary resources after confirming they are no longer needed.
- Review Cost Analysis at resource-group and subscription scope.
- Check budgets and notification settings periodically.
- Review region, SKU, storage and networking charges before creating resources.
- Do not treat a budget as a hard spending cap.

## 8. Validation summary

| Area | Validation performed | Result |
|---|---|---|
| VNet | Reviewed address space, region and subnet inventory | Two subnets confirmed |
| NSG | Reviewed custom and default rules; checked subnet association | Three custom inbound rules; associated with web subnet |
| Entra ID | Inspected tenant, user, directory role and authentication methods | Portal settings reviewed |
| Security group | Reopened Members page | One direct member confirmed |
| RBAC | Inspected subscription role assignments and role definitions | Owner inheritance and Reader/VM Contributor permissions reviewed; no new assignment |
| Azure Policy | Inspected subscription initiative and VM resource compliance | 56% subscription resource compliance shown; findings reviewed, not remediated |
| Resource locks | Inspected resource-group Locks blade | No locks present |
| Tags | Inspected resource-group and network-resource tags | Project tags visible |
| Cost Analysis | Reviewed December 2026 resource-group cost view | Actual cost displayed as less than CA$0.01 |
| Budget | Created and verified budget entry | Monthly CA$20 budget created |

## 9. Security, cost and operational boundaries

This was a controlled learning environment. The following limitations must remain visible in any assessment of the result:

1. **No end-to-end network traffic test:** no VM was deployed into the new VNet for connectivity testing.
2. **Management subnet controls:** no NSG was shown as associated with `snet-management` during inspection.
3. **Policy findings not remediated:** the Azure Security Benchmark findings were reviewed only. Some assessments lacked prerequisites for Machine Configuration.
4. **No resource lock:** the resource group had no lock at the time of inspection.
5. **RBAC changes avoided:** the existing subscription Owner assignment was inspected; no extra role assignment was created.
6. **Budget is not a spending cap:** it monitors costs but does not stop resource consumption.
7. **Budget notifications require confirmation:** the separate Cost Alerts view showed no alert rules; verify the budget's alert thresholds and recipients before relying on notifications.
8. **Point-in-time cost data:** the Cost Analysis value is specific to the date and scope viewed and may update later.

## 10. Evidence package

A consolidated evidence PDF for this project will be stored separately in the repository's `Lab-Evidence/` directory.

Planned evidence file:

`Lab-Evidence/Enterprise-Azure-Infrastructure-Foundation-Evidence.pdf`

The evidence package should contain portal captures for:

- VNet overview, address space and subnet inventory.
- NSG custom inbound rules and subnet association.
- Entra ID group membership and relevant identity settings.
- RBAC role and scope inspection.
- Azure Policy initiative compliance and VM resource compliance findings.
- Resource-group locks and tags.
- Cost Analysis and the created monthly budget.

Screenshots should avoid exposing credentials, access tokens, connection strings, personal identifiers or other sensitive information.

## 11. Outcome

The project established and inspected the core building blocks of an Azure infrastructure foundation: network segmentation, subnet-level traffic rules, identity grouping, RBAC scope awareness, policy compliance review, resource organization and cost monitoring.

The key operational lesson is that a cloud foundation is not complete merely because resources exist. It must also be governed, observable, cost-aware and validated. This project records both the controls that were configured and the areas that still need deeper testing or remediation, providing a reliable baseline for the next Azure administration and infrastructure automation exercises.
