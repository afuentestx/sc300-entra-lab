# Lab 25: Azure RBAC vs Entra Roles, and Elevate Access End to End

| | |
|---|---|
| **SC-300 domain** | D2: Implement authentication and access management (manage access to Azure resources) |
| **Objective** | Show the boundary between Entra roles and Azure RBAC, use elevate access correctly, and design least-privilege Azure role assignments |
| **License needed** | None for Azure RBAC itself; an **Azure subscription** to hold resources |

## 1. Requirement
- A Global Administrator must be able to **regain control of Azure subscriptions** (for example, after the only owner leaves), and give that access back up afterwards.
- Design least-privilege access for common Azure requests.

## 2. What I configured
1. **Entra ID → Properties → Access management for Azure resources = Yes** (elevate access).
2. Azure portal → **Management groups → Tenant Root Group → Access control (IAM)**: confirmed the admin account now had **User Access Administrator at root scope ("/")**.
3. Looked for subscriptions while elevated: **none in the lab tenant**. My licences (M365 E5) are per-user; an **Azure subscription is a separate container attached to the tenant**, and the lab tenant didn't have one yet.
4. Set elevate access back to **No**.

## 3. Why this design (least-privilege decisions)
| Request | Choice | Why not the alternatives |
|---|---|---|
| Create/delete resources in one RG, can't grant access | **Contributor** on the **RG** | Owner can grant access; subscription scope is too wide |
| Manage role assignments, can't build | **User Access Administrator** | Owner also builds |
| An app reads blobs in one storage account | **Storage Blob Data Reader** on that account | **Reader** has no DataActions (sees the account, not the data) |
| Reader on 12 subscriptions, including future ones | One assignment at a **management group** | 12 assignments drift over time |
| GA can't see subscriptions | **Elevate access**, then turn it off | **PIM** activates roles you're already eligible for; it doesn't bridge Entra to Azure |
| Reset passwords for one department | **Entra** role (Helpdesk Admin) scoped to an **AU** | Azure RBAC doesn't manage directory objects |

## 4. Verification
- While elevated, the Tenant Root Group IAM listed the admin as **User Access Administrator** at root.
- After switching back to **No**, the Azure portal showed nothing for that account: **Global Administrator has no Azure resource access by default.**

## 5. What I learned
- **Entra roles run the directory; Azure roles run resources.** Their only bridge is elevate access.
- **Conditional Access: the strictest rule wins. Azure RBAC: permissions add up.** `NotActions` only trims one role; it isn't a deny.
- Azure role changes are in the **Activity log**; Entra role changes are in the **audit logs**.
- Licences go on people, subscriptions go on the tenant, and RBAC connects people to resources.

_Follow-up: hands-on role assignments (control- and data-plane roles, Check access, Activity log) are in [Lab 28](../lab28-managed-identities-azure-rbac/README.md)._
