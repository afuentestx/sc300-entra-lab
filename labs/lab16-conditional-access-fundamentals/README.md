# Lab 16: Conditional Access Fundamentals: Named Locations and First Policies in Report-Only

| | |
|---|---|
| **SC-300 domain** | D2: Implement authentication and access management |
| **Objective** | Build a first set of Conditional Access policies (admins, legacy authentication, location-based MFA) safely in report-only mode |
| **License needed** | **P1** (Conditional Access, named locations); risk conditions would need P2 |

## 1. Requirement
The tenant still relies on security defaults: everyone gets the same MFA rules, with no exceptions and no conditions. The organization needs targeted rules: stronger sign-in for administrators, no legacy protocols, and MFA when users are outside the office. Nothing may be enforced until its impact is known.

## 2. What I configured
1. Reviewed the **security defaults** banner, the **Microsoft-managed policies** and the **policy templates** (Zero Trust, Remote work, Emerging threats).
2. Created **named locations**:
   - `NL-Allowed-Countries` (countries location)
   - `NL-Office` (IP range, **marked as trusted**)
3. Created three policies, all in **report-only**:
   | Policy | Users | Condition | Grant |
   |---|---|---|---|
   | `CA01-Admins-PhishRes-MFA` | Global Admin + Privileged Role Admin roles | All resources | **Authentication strength**: custom phishing-resistant |
   | `CA02-Block-Legacy-Auth` | All users | Client apps: **Exchange ActiveSync + Other clients** | **Block** |
   | `CA03-MFA-Outside-Office` | Pilot group | Locations: include **any**, exclude **trusted** | Require MFA |
4. Used **What If** to simulate sign-ins. It needed an **IP address, the matching country and a device platform**.

## 3. Why this design
| Requirement | Choice | Why not the alternatives |
|---|---|---|
| Rules with conditions and exceptions | **Conditional Access** (P1) | Security defaults are all-or-nothing, with no exclusions; per-user MFA is legacy |
| Stop protocols that can't do MFA | **Client apps** condition → EAS + Other clients → Block | Device platforms or locations don't identify the protocol |
| MFA only away from the office | Location **include any / exclude trusted** | Including the office would invert the logic |
| Know the impact first | **Report-only** | "On" could lock out users or admins on day one |

## 4. Verification
- What If showed which policies would apply, with the reason for each.
- All three policies stayed in report-only. Security defaults remained enabled until the safe cut-over (lab 17).

## 5. What I learned
- CA is evaluated **after the first factor**. **If no policy applies, access is allowed.** CA isn't a firewall.
- **All applicable policies must be satisfied**, and **Block wins**. Inside a policy, **exclude wins** over include.
- "Require **one** of the selected controls" = OR; "require **all**" = AND.
