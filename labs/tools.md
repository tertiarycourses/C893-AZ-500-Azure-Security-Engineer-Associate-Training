# Lab Tools

## Required

- Azure subscription or instructor-provided sandbox
- Microsoft Entra tenant access
- Azure portal
- Azure CLI
- Azure PowerShell
- Visual Studio Code

## Recommended

- Microsoft Defender for Cloud
- Microsoft Sentinel
- GitHub or Azure DevOps access for DevOps security
- REST Client or Postman
- Diagramming tool for network and security architecture

## Verification

```bash
az account show
```

```powershell
Get-AzContext
```

## Cost Control

Before leaving each lab:

1. Delete temporary resources.
2. Check for firewalls, gateways, public IPs, VMs, AKS clusters, SQL databases, Sentinel workspaces, and Defender-enabled resources.
3. Record cleanup completion in your lab notes.
