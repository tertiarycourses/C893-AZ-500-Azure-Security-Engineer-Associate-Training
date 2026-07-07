# Lab 06: Storage and SQL Security Controls

## Domain

Domain 3: Secure Compute, Storage, and Databases

## Scenario

Data workloads must be protected against unauthorized access, accidental deletion, ransomware, and data exposure. You must secure Azure Storage and Azure SQL.

## Objectives

- Configure storage account access control.
- Manage storage keys and access methods.
- Protect Blob and File data.
- Configure BYOK and double encryption concepts.
- Secure Azure SQL Database and SQL Managed Instance.

## Steps

### Step 1: Secure Storage Account Access

1. Review public network access.
2. Configure firewall or private access where permitted.
3. Compare shared key, SAS, Entra authorization, and managed identity access.
4. Document recommended access method.

### Step 2: Protect Storage Data

1. Enable soft delete and versioning.
2. Review immutable storage policies.
3. Review backup options for Azure Files.
4. Review BYOK and double encryption options.

### Step 3: Secure Azure SQL Authentication

1. Enable or review Microsoft Entra database authentication.
2. Review least-privilege database roles.
3. Review firewall and private endpoint settings.
4. Document access validation.

### Step 4: Configure SQL Data Protection

1. Enable auditing.
2. Review dynamic data masking.
3. Review Transparent Data Encryption.
4. Review Always Encrypted use cases.
5. Document alerting and monitoring requirements.

## Deliverables

- Storage access control plan
- Storage data protection evidence
- SQL authentication and auditing notes
- SQL encryption and masking recommendations

## Cleanup

Delete temporary storage accounts, containers, file shares, SQL servers, databases, private endpoints, and test data where permitted.
