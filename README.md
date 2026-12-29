# sc300-entra-lab

Hands-on **Microsoft Entra ID** identity and access management labs, built while preparing for **Microsoft SC-300: Identity and Access Administrator**.

Each lab starts with a requirement, then covers what I configured, **why I chose that design over the alternatives**, how I checked it, and what I learned.

> All tenant IDs, domains, usernames and other identifiers in this repo are redacted or replaced with placeholders (`contoso.onmicrosoft.com`). The labs ran in a personal test tenant, never a production environment.

## Start here
| Lab | What it covers |
|---|---|
| [17: Replacing security defaults with Conditional Access](labs/lab17-security-defaults-to-conditional-access/README.md) | Moving a tenant to Conditional Access without locking anyone out: emergency access account, report-only, What If, go-live |
| [16: Conditional Access fundamentals](labs/lab16-conditional-access-fundamentals/README.md) | Named locations and first policies: admin sign-in, legacy authentication, MFA outside the office |
| [25: Azure RBAC vs Entra roles](labs/lab25-azure-rbac-elevate-access/README.md) | Where Entra roles stop and Azure roles start, and how to use elevate access safely |
| [28: Managed identities and Azure RBAC](labs/lab28-managed-identities-azure-rbac/README.md) | Giving Azure resources access without stored credentials, and cleaning up stale role assignments |
| [04: Scoped helpdesk delegation](labs/lab04-administrative-units/README.md) | Limiting a helpdesk admin to one administrative unit |

## What the labs cover
- **Identity management:** users, bulk provisioning, joiner/mover/leaver handling, delete and restore, dynamic groups, group-based licensing
- **Least-privilege administration:** Entra roles, scoped role assignments, administrative units, custom roles
- **Conditional Access:** named locations, legacy authentication block, authentication strength for admins, emergency access, report-only and What If testing
- **Access to Azure resources:** Azure RBAC vs Entra roles, elevate access, managed identities, control-plane and data-plane roles
- **Tenant and external access:** domains, branding, tenant properties, B2B guest access
- **Automation:** Microsoft Graph PowerShell

## All published labs
| # | Lab |
|---|---|
| 01 | [Tenant baseline, lab accounts and Graph PowerShell](labs/lab01-tenant-baseline/README.md) |
| 02 | [Tenant configuration: domains, branding, properties, user settings](labs/lab02-tenant-configuration/README.md) |
| 03 | [Entra RBAC and least-privilege role assignment](labs/lab03-entra-rbac/README.md) |
| 04 | [Scoped helpdesk delegation with administrative units](labs/lab04-administrative-units/README.md) |
| 05 | [User lifecycle and group-based licensing](labs/lab05-user-lifecycle-licensing/README.md) |
| 06 | [Dynamic groups, naming and expiration policies](labs/lab06-dynamic-groups/README.md) |
| 09 | [B2B collaboration and guest access controls](labs/lab09-b2b-guest-access/README.md) |
| 16 | [Conditional Access fundamentals: named locations and first policies in report-only](labs/lab16-conditional-access-fundamentals/README.md) |
| 17 | [Replacing security defaults with Conditional Access](labs/lab17-security-defaults-to-conditional-access/README.md) |
| 25 | [Azure RBAC vs Entra roles, and elevate access end to end](labs/lab25-azure-rbac-elevate-access/README.md) |
| 28 | [Managed identities (system- vs user-assigned) and hands-on Azure RBAC](labs/lab28-managed-identities-azure-rbac/README.md) |

Numbers follow my study plan. More write-ups will be added after I check them for private details.

## Lab environment
- Microsoft Entra ID test tenant (Free, then P2 trial, then M365 E5 trial)
- Microsoft Entra admin center and Azure portal
- Microsoft Graph PowerShell SDK

## Certification status
**SC-300: Microsoft Certified: Identity and Access Administrator Associate**, in progress. Target: January 2027.

## About me
Service desk leader with 20+ years in IT support, now moving into hands-on identity and access management. I work daily with Active Directory and Microsoft Entra ID: user accounts, MFA, Temporary Access Pass, password resets, and just-in-time admin access through PIM.

[LinkedIn](https://www.linkedin.com/in/adan-adam-fuentes-855830207/)
