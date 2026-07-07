# Lab 04: Private Access, App Service Integration, Firewall, WAF, Front Door, and DDoS

## Domain

Domain 2: Secure Networking

## Scenario

Public and private applications need secure access patterns. You must plan private connectivity, TLS, Firewall, Application Gateway, Front Door, WAF, CDN, and DDoS Protection.

## Objectives

- Implement service endpoints, private endpoints, and Private Link services.
- Plan network integration for App Service, Functions, ASE, and SQL Managed Instance.
- Implement TLS, Azure Firewall, Application Gateway, Front Door, WAF, and DDoS Protection recommendations.

## Steps

### Step 1: Configure Private Access

1. Compare service endpoints and private endpoints.
2. Create a private endpoint for a supported service if permitted.
3. Configure private DNS zone integration.
4. Validate private name resolution.

### Step 2: Plan App Network Integration

1. Review App Service VNet integration.
2. Review Function App networking options.
3. Review ASE security requirements.
4. Review SQL Managed Instance network security.

### Step 3: Design Public Edge Protection

1. Configure or design TLS termination.
2. Compare Application Gateway and Azure Front Door.
3. Add WAF policy recommendations.
4. Include CDN considerations where needed.

### Step 4: Plan Firewall and DDoS

1. Design Azure Firewall and Firewall Manager policies.
2. Define inbound, outbound, and east-west inspection.
3. Recommend when to use DDoS Protection.
4. Document logging and monitoring requirements.

## Deliverables

- Private access design
- App network integration notes
- Firewall, WAF, Front Door, and DDoS design
- Validation evidence

## Cleanup

Delete temporary private endpoints, DNS zones, firewall resources, WAF policies, public IPs, and test apps where permitted.
