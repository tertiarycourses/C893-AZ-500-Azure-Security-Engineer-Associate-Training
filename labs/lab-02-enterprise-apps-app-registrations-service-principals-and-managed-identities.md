# Lab 02: Enterprise Apps, App Registrations, Service Principals, and Managed Identities

## Domain

Domain 1: Secure Identity and Access

## Scenario

Applications need secure access to Azure resources and Microsoft Graph. You must manage enterprise applications, app registrations, OAuth grants, service principals, and managed identities.

## Objectives

- Manage access to enterprise applications.
- Manage app registrations and permission scopes.
- Manage app registration permission consent.
- Manage and use service principals.
- Manage managed identities.

## Steps

### Step 1: Review Enterprise Applications

1. Open Microsoft Entra enterprise applications.
2. Review assignment required settings.
3. Review users and groups assigned to a selected application.
4. Document application access controls.

### Step 2: Create an App Registration

1. Create an app registration.
2. Configure redirect URI if required.
3. Add API permission scopes.
4. Review delegated and application permissions.

### Step 3: Manage Consent

1. Review admin consent workflow.
2. Grant consent only if permitted.
3. Review OAuth permission grants.
4. Document consent risk and review process.

### Step 4: Use a Service Principal

1. Create or review the service principal.
2. Assign it least-privilege access to a test resource group.
3. Test authentication where permitted.
4. Review credential expiry and rotation.

### Step 5: Use Managed Identity

1. Enable a system-assigned managed identity on a supported resource.
2. Assign least-privilege access to a target resource.
3. Retrieve a token or access a resource without storing credentials.
4. Document when managed identity is preferred.

## Deliverables

- Enterprise application access notes
- App registration and consent summary
- Service principal access matrix
- Managed identity validation evidence

## Cleanup

Delete temporary app registrations, credentials, service principals, managed identities, and role assignments where permitted.
