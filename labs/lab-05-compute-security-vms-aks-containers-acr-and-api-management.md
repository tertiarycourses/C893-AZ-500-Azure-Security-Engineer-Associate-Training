# Lab 05: Compute Security for VMs, AKS, Containers, ACR, and API Management

## Domain

Domain 3: Secure Compute, Storage, and Databases

## Scenario

Compute workloads require secure access, workload isolation, container monitoring, registry access control, disk encryption, and secure API exposure.

## Objectives

- Secure VM remote access with Bastion and JIT.
- Configure AKS network isolation, authentication, security, and monitoring.
- Configure monitoring for ACI and Container Apps.
- Manage access to ACR.
- Configure disk encryption and API Management security recommendations.

## Steps

### Step 1: Secure VM Access

1. Compare public RDP/SSH, Bastion, and JIT.
2. Configure Bastion or JIT if permitted.
3. Validate access flow.
4. Document audit evidence.

### Step 2: Secure AKS

1. Review private cluster and network isolation options.
2. Review Azure RBAC and Kubernetes RBAC.
3. Review managed identities and workload identity.
4. Review monitoring and policy add-ons.

### Step 3: Secure Containers and Registry

1. Review security monitoring for ACI and Container Apps.
2. Configure ACR access control.
3. Review image scanning options.
4. Document pull permissions.

### Step 4: Configure Encryption and API Security

1. Review Azure Disk Encryption, encryption at host, and confidential disk encryption.
2. Review API Management authentication and authorization patterns.
3. Review TLS, subscription keys, OAuth, and policy controls.
4. Document recommended controls.

## Deliverables

- Compute security checklist
- AKS security design
- Container and ACR access notes
- Disk encryption and APIM security recommendations

## Cleanup

Delete temporary VMs, Bastion resources, AKS clusters, container resources, ACRs, disks, and APIM instances where permitted.
