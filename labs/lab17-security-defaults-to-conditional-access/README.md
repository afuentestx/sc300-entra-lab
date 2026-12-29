# Lab 17: Replacing Security Defaults with Conditional Access: Emergency Access, Report-Only, What If, Go-Live

| | |
|---|---|
| **SC-300 domain** | D2: Implement authentication and access management |
| **Objective** | Move a tenant from security defaults to a Conditional Access baseline without locking anyone out |
| **License needed** | **P1** (Conditional Access) |

## 1. Requirement
Replace security defaults with a Conditional Access baseline (MFA for everyone, legacy authentication blocked). There must always be a way back in if a policy is misconfigured, and the switch must leave no window where MFA isn't required.

## 2. What I configured
1. **Emergency access (break-glass) account**:
   - cloud-only `breakglass01@contoso.onmicrosoft.com` *(placeholder)*, generic display name
   - **Global Administrator, active and permanent** (not PIM-eligible)
   - registered a **passkey**, then tested sign-in with it
2. Group `CA-Exclude-EmergencyAccess`, **excluded from every CA policy**.
3. Created `CA00-AllUsers-Require-MFA` (All users, All resources, Require MFA) in **report-only**.
4. Read the **Report-only** tab of real sign-ins (Success / Failure / User action required / Not applied).
5. **What If**:
   - the break-glass account → **no policies apply** ✅
   - a test user with Exchange ActiveSync → the legacy-block policy applies
6. **Go-live** (with a second admin session open):
   - disabled security defaults ("My organization is using Conditional Access")
   - **immediately** set CA00 + the legacy-block policy to **On**
   - tested: the test user got an MFA prompt; the admin session still worked

## 3. Why this design
| Requirement | Choice | Why not the alternatives |
|---|---|---|
| A way in if CA breaks | **Two** cloud-only emergency accounts (one in the lab), excluded from CA | A synced or named admin account depends on AD, sync or one person |
| Permanent GA on the emergency account | **Active, permanent** assignment | PIM activation could be the very thing that's broken |
| Strong sign-in for the emergency account | **Passkey** (phishing-resistant) | Microsoft enforces MFA on admin portals, so a password alone won't work |
| No MFA gap during the switch | Disable defaults, then **immediately** turn the baseline On | Policies left in report-only = nobody required to do MFA |

## 4. Verification
- Break-glass passkey sign-in worked; What If showed **no policies** for it.
- After go-live: the test user was prompted for MFA, and a second admin window stayed signed in.

## 5. What I learned
- **What If = before** (simulate) · **Report-only = after** (real sign-ins, not enforced) · **Sign-in logs = what really happened**.
- "**User action required**" = the user would have been **prompted**; "Failure" = would have been **blocked**.
- Report-only only evaluates sign-ins **after** the policy is created.
- Emergency account checklist: **two, cloud-only, nobody's name, always Global Admin, excluded from CA, phishing-resistant, monitored, tested**.
