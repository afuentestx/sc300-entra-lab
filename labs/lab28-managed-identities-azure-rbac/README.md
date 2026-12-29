# Lab 28: Managed Identities (System- vs User-Assigned) and Hands-On Azure RBAC

> 🔒 All identifiers are redacted. Subscription, principal and object IDs are never shown.

| | |
|---|---|
| **SC-300 domain** | D3: Plan and implement workload identities (+ D2 Azure resource access) |
| **Exam objective** | Plan and implement managed identities; assign Azure roles |
| **License needed** | Free (an Azure pay-as-you-go subscription with a budget alert; resources used cost nothing) |

## 1. Requirement
- Azure workloads must access resources **without storing any credentials**.
- Some identities must be **shared and pre-authorized**; others must **disappear with their resource**.
- Grant least-privilege access and prove it in the logs.

## 2. What I configured
1. Azure portal → **Resource groups**: `rg-sc300-lab`.
2. **Managed Identities → + Create**: user-assigned `uami-sc300-lab`.
3. **Automation Accounts → + Create**: `aa-sc300-lab` with **system-assigned identity = On**.
4. **rg-sc300-lab → Access control (IAM) → Add role assignment:**
   - **Reader** → the Automation account's **system-assigned** identity
   - **Storage Blob Data Reader** → **uami-sc300-lab** (data-plane role)
   - **Reader** → a test user
5. **Check access** for the test user, and **Activity log → Create role assignment** for the audit trail.
6. **Lifecycle test:** deleted `aa-sc300-lab`.

Read-only review of how a managed identity gets a **Microsoft Graph application permission** (there's no portal blade for it):
```powershell
$mi    = Get-MgServicePrincipal -Filter "displayName eq 'uami-sc300-lab'"
$graph = Get-MgServicePrincipal -Filter "appId eq '00000003-0000-0000-c000-000000000000'"
$role  = $graph.AppRoles | Where-Object Value -eq "User.Read.All"
# Not run in this lab:
# New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId $mi.Id -PrincipalId $mi.Id -ResourceId $graph.Id -AppRoleId $role.Id
```

## 3. Why this design
| Need | Choice | Why not the alternatives |
|---|---|---|
| Many resources share one identity, permissions granted **before** they exist | **User-assigned** MI | System-assigned is 1:1 and only exists after the resource |
| Identity must be **removed automatically** with its resource | **System-assigned** MI | User-assigned survives and must be cleaned up manually |
| Read blob **data** | **Storage Blob Data Reader** | **Reader** sees the storage account, not the data |
| Code runs in Azure | Managed identity | A service principal secret would have to be stored and rotated |
| Attach existing identities, not create them | **Managed Identity Operator** | Contributor would also create/delete |

## 4. Verification
- `uami-sc300-lab` appears in **Enterprise apps (filter: Managed Identities)** and **not** in App registrations: a managed identity is a service principal with no blueprint.
- With the Automation account created, the filter showed **two** managed identities; the system-assigned one is **named after its resource**.
- Check access: test user = **Reader** on the RG. Activity log: the role assignments were initiated by the lab admin.
- After deleting the Automation account, its **system-assigned identity disappeared**, the user-assigned identity stayed, and the RG's IAM showed a **stale role assignment** (unknown name/type, "Identity not found"), which I removed.

## 5. What I learned
- **A managed identity is a service principal whose password Azure keeps.** Nothing to leak, nothing to rotate.
- **System-assigned is born and dies with its resource; user-assigned lives on its own and can be shared.**
- **Deleting an identity doesn't delete its role assignments.** Stale assignments must be cleaned up.
- Outside Azure: on-prem servers → **Azure Arc**; GitHub / Kubernetes / other clouds → **workload identity federation**.

## 6. Cleanup
Deleted the Automation account and the stale assignment. Kept `rg-sc300-lab` and `uami-sc300-lab` for a later lab.
