# C893 AZ-500 Azure Security Engineer Associate Training

Hands-on labs for learners preparing for the AZ-500 Microsoft Azure Security Technologies exam.

## Course Information

- **Course Code:** C893
- **Course Title:** AZ-500 Azure Security Engineer Associate Training
- **Duration:** 4 days / 30 hours
- **Level:** Intermediate
- **Course Registration:** [AZ-500 Azure Security Engineer Associate Training](https://www.tertiarycourses.com.sg/az-500-azure-security-engineer-associate-exam-prep.html)
- **Reference:** [Microsoft AZ-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-500)
- **Exam Note:** Microsoft states that AZ-500 retires on August 31, 2026. These labs follow the January 22, 2026 skills outline.

## Labs

### Domain 1: Secure Identity and Access (15-20%)

| Lab | Title | Focus Area |
| --- | --- | --- |
| 01 | [Azure RBAC, Custom Roles, PIM, MFA, and Conditional Access](labs/lab-01-rbac-custom-roles-pim-mfa-and-conditional-access.md) | Built-in roles, custom roles, PIM, MFA, Conditional Access |
| 02 | [Enterprise Apps, App Registrations, Service Principals, and Managed Identities](labs/lab-02-enterprise-apps-app-registrations-service-principals-and-managed-identities.md) | OAuth grants, app permissions, consent, service principals, managed identities |

### Domain 2: Secure Networking (20-25%)

| Lab | Title | Focus Area |
| --- | --- | --- |
| 03 | [Virtual Network Security, VPN, ExpressRoute, and Network Watcher](labs/lab-03-virtual-network-security-vpn-expressroute-and-network-watcher.md) | NSGs, ASGs, UDRs, peering, VPN, Virtual WAN, ExpressRoute encryption, Network Watcher |
| 04 | [Private Access, App Service Integration, Firewall, WAF, Front Door, and DDoS](labs/lab-04-private-access-firewall-waf-front-door-and-ddos.md) | Service endpoints, private endpoints, Private Link, App Service, SQL MI, Firewall, WAF, Front Door, DDoS |

### Domain 3: Secure Compute, Storage, and Databases (20-25%)

| Lab | Title | Focus Area |
| --- | --- | --- |
| 05 | [Compute Security for VMs, AKS, Containers, ACR, and API Management](labs/lab-05-compute-security-vms-aks-containers-acr-and-api-management.md) | Bastion, JIT, AKS isolation, container monitoring, ACR access, disk encryption, APIM security |
| 06 | [Storage and SQL Security Controls](labs/lab-06-storage-and-sql-security-controls.md) | Storage access control, keys, Azure Files, Blob access, soft delete, immutable storage, BYOK, SQL auth, auditing, masking, TDE, Always Encrypted |

### Domain 4: Secure Azure Using Microsoft Defender for Cloud and Microsoft Sentinel (30-35%)

| Lab | Title | Focus Area |
| --- | --- | --- |
| 07 | [Azure Policy, Key Vault, Backup Protection, and Asset Management](labs/lab-07-policy-key-vault-backup-protection-and-asset-management.md) | Policy initiatives, Key Vault networking, RBAC, keys, secrets, certs, rotation, backup controls, assets |
| 08 | [Microsoft Defender for Cloud Posture, Compliance, and Multi-Cloud](labs/lab-08-defender-for-cloud-posture-compliance-and-multicloud.md) | Secure Score, inventory, compliance, custom standards, AWS/GCP connectors, EASM |
| 09 | [Threat Protection, DevOps Security, and Vulnerability Management](labs/lab-09-threat-protection-devops-security-and-vulnerability-management.md) | Defender plans, Servers, Databases, Storage, agentless scanning, vulnerability management, DevOps security |
| 10 | [Sentinel Monitoring, Automation, and AZ-500 Readiness Capstone](labs/lab-10-sentinel-monitoring-automation-and-az-500-readiness.md) | Defender alerts, workflow automation, DCRs, Sentinel connectors, analytics rules, automation, capstone readiness |

## Learner Guide

Start with the detailed step-by-step guide:

[LG-AZ-500-Azure-Security-Engineer-Associate-Training.md](LG-AZ-500-Azure-Security-Engineer-Associate-Training.md)

## Lab Requirements

- Azure subscription or approved training sandbox
- Microsoft Entra tenant access
- Azure portal access
- Azure CLI
- Azure PowerShell
- Visual Studio Code
- Optional Microsoft Defender for Cloud and Microsoft Sentinel access
- Optional GitHub or Azure DevOps organization for DevOps security labs

## Repository Description

10 hands-on AZ-500 Azure Security labs covering identity, RBAC, PIM, MFA, Conditional Access, app registrations, managed identities, network security, Private Link, Firewall, WAF, compute security, storage, SQL, Key Vault, Azure Policy, Defender for Cloud, Sentinel, compliance, threat protection, automation, and readiness.
