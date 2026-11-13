# Lab 09: B2B Collaboration and Guest Access Controls

| | |
|---|---|
| **SC-300 domain** | D1: Implement and manage user identities |
| **Objective** | Invite and manage guest users; configure external collaboration settings |
| **License needed** | Entra ID Free (guest P1/P2 features are billed per monthly active user) |

## 1. Requirement
Partner staff need access to company resources using **their own credentials**, and their access must end when they leave the partner. The organization must control who can invite guests, what guests can see, and which domains can be invited.

## 2. What I configured
1. Reviewed **External collaboration settings** (`Entra ID → External Identities`): guest user access, guest invite settings, self-service sign-up, leave settings, collaboration restrictions.
2. Reviewed **All identity providers**: Microsoft Entra ID, email one-time passcode and Microsoft account were configured; Google and Facebook were available.
3. **Invited a guest** (`Users → New user → Invite external user`) using a personal email address and redeemed the invitation in a private browser window.
4. Added the guest to a Microsoft 365 group.
5. Configured a collaboration restriction **deny list** (`fabrikam.com`), tested it, then reverted it.
6. Renamed the tenant's display name, because guests saw the generic "Default Directory" name.
7. Queried guests with **Microsoft Graph PowerShell**:
   ```powershell
   Get-MgUser -Filter "userType eq 'Guest'" -Property DisplayName,UserType,ExternalUserState,CreationType
   ```

## 3. Why this design
| Option | Decision |
|---|---|
| **B2B collaboration (guest invitation)** | ✅ The partner's home organization owns the credentials and MFA; access ends when they leave |
| Member accounts for partners | ❌ Extra passwords to manage; account keeps working after the person leaves the partner |
| External ID external tenant | ❌ That's for **customers / consumers**, not business partners |
| Guest invite: "only specific admin roles" + **Guest Inviter** | ✅ Least privilege for organizations that need tighter control (the default lets anyone invite) |
| Guest access: **restricted** | ✅ When guests must not see other members of their groups |

## 4. Verification
- The guest's UPN used the external format `guest_fabrikam.com#EXT#@contoso.onmicrosoft.com`, with **User type = Guest** and **Creation type = Invitation**.
- The invitation email didn't arrive, so I redeemed through the **invitation link**. The guest had no Entra account, Microsoft account or federated IdP, so Entra used **email one-time passcode** (the fallback in the redemption order).
- **Invitation state** changed from pending to **Accepted**.
- As the guest, **My Account → Organizations** listed the inviting tenant.
- With the deny list active, inviting `test@fabrikam.com` failed: *"your organization does not allow collaboration with the domain"*. Then I reverted to allow all domains.

## 5. Screenshots
_No screenshots for this lab. The guest profile and invitation pages show personal email addresses, so the results are described in section 4 instead._

## 6. What I learned
- **External vs internal** = where the user signs in. **UserType Guest vs Member** = what they can see in my directory.
- The domain allow/deny list applies to **new invitations only**. Existing guests keep access until an access review or manual removal.
- **Reset redemption status** re-links a guest to a new email/account and keeps their groups and access. Deleting and re-inviting loses them.
- Inviting (admin creates the guest object) and email OTP (how the guest proves who they are) are two separate steps.
