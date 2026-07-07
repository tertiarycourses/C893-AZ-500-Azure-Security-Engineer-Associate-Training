# Lab 01: Azure RBAC, Custom Roles, PIM, MFA, and Conditional Access

## Domain

Domain 1: Secure Identity and Access

## Scenario

A security team needs least-privilege access for Azure administrators and privileged operations. You must configure RBAC, custom roles, PIM, MFA, and Conditional Access controls.

## Objectives

- Manage Azure built-in role assignments.
- Manage custom roles.
- Plan and manage PIM settings and assignments.
- Implement MFA and Conditional Access for Azure resources.

## Steps

### Step 1: Review Existing Access

1. Open the subscription Access control blade.
2. Review inherited role assignments.
3. Identify owner, contributor, reader, and security-specific roles.
4. Document overprivileged assignments.

### Step 2: Assign Built-In Roles

1. Create or select a test security group.
2. Assign Reader at resource group scope.
3. Assign a security-specific role where appropriate.
4. Validate access boundaries.

### Step 3: Create a Custom Role

1. Define required actions and not actions.
2. Create a custom role at subscription scope.
3. Assign the role to a test group.
4. Validate allowed and denied operations.

### Step 4: Configure PIM

1. Review eligible and active assignments.
2. Configure assignment duration and approval if available.
3. Activate a role in a controlled test.
4. Review audit history.

### Step 5: Configure MFA and Conditional Access

1. Create a test Conditional Access policy.
2. Target a test group.
3. Require MFA for Azure management access.
4. Test in report-only mode before enforcement.

## Deliverables

- RBAC assignment matrix
- Custom role definition notes
- PIM activation evidence
- Conditional Access and MFA validation notes

## Cleanup

Remove temporary role assignments, custom roles, PIM assignments, and test Conditional Access policies where permitted.
