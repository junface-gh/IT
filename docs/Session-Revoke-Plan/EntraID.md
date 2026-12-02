# Entra ID Configuration

This page describes what was configured in **Microsoft Entra ID** to respond to session hijacking. It consists of **Conditional Access** to block at sign-in, **CAE** to apply session invalidation quickly, **Token Protection** to prevent token replay, and an **app registration** that lets the automation call the Graph API.

Menu paths follow the Microsoft Entra admin center (entra.microsoft.com).

---

## 1. Manual Session Revoke Procedure

Separately from the automation, a standard procedure was defined first so IT staff can act right away. The automated response chain follows the same order.

| Step | Action | Menu |
|---|---|---|
| 1 | **Revoke sessions** | Entra ID > Users > All users > select the user > **Revoke sessions** at the top of the overview |
| 2 | **Delete MFA methods** | Same user > **Authentication methods** > delete phone, Microsoft Authenticator, Windows Hello for Business, FIDO2 and others |
| 3 | **Block sign-in** | Add the user to the sign-in block security group (the target of a Conditional Access block policy) |
| 4 | **Reset password** | Same user > **Reset password** (require a change at next sign-in) |
| 5 | **Follow-up checks** | Review inbox rules, app consents and recent sign-ins |
| 6 | **Remove the block** | After verifying identity, remove the user from the block group; the user changes the password and re-registers MFA |

**Why this order**

- With a revoke alone, the attacker can sign in again with the stolen password and **the MFA method they added**.
- With a password change alone, sessions that were already issued stay valid.
- So the four actions are bundled as one set.
- Token invalidation can take a few minutes after a revoke, so the sign-in block covers that gap.

---

## 2. App Registration for Automation

A dedicated app was registered so n8n can read sign-in logs and run response actions through the Microsoft Graph API.

### 2.1 Create the app

1. **Entra ID > App registrations > New registration**
2. Name: a name dedicated to security automation
3. Supported account types: **Accounts in this organizational directory only**
4. Redirect URI: left empty (Client Credentials flow, where the app acts with its own permissions and no user sign-in)
5. After registration, store the **Application (client) ID** and **Directory (tenant) ID** in the n8n credential

### 2.2 API permissions (Application permissions)

Only the required permissions were added under **API permissions > Add a permission > Microsoft Graph > Application permissions**, followed by **Grant admin consent**.

| Purpose | Permission | API used |
|---|---|---|
| Read sign-in logs | `AuditLog.Read.All` | `GET /auditLogs/signIns` |
| Read the monitored group | `GroupMember.Read.All` | `GET /groups/{id}/members` |
| Revoke sessions | `User.RevokeSessions.All` | `POST /users/{id}/revokeSignInSessions` |
| Read and delete MFA methods | `UserAuthenticationMethod.ReadWrite.All` | `GET/DELETE /users/{id}/authentication/...` |
| Add to the sign-in block group | `GroupMember.ReadWrite.All` | `POST /groups/{id}/members/$ref` |
| Reset password | `User-PasswordProfile.ReadWrite.All` | `PATCH /users/{id}` |

- For each function, the **least privileged** permission was chosen. Broad permissions such as `Directory.ReadWrite.All` are not used.
- The Microsoft Graph documentation states that an app-only password reset needs, in addition to the permission, an **Entra role of at least User Administrator**. That role is assigned to the app's service principal.
- The sign-in log API works in tenants with an Entra ID P1 or higher license.

### 2.3 Client secret

1. **Certificates & secrets > Client secrets > New client secret**
2. Set an expiry period and store the **Value** only in the n8n credential, right after it is created
3. Put the expiry date on the calendar and rotate the secret before it expires

---

## 3. Conditional Access

The first line of defense against session hijacking is **blocking at sign-in**. Policies were configured based on location and device state.

**Policy rules**

- Deploy every new policy as **Report-only** first, check the impact on the *Conditional Access* tab of the sign-in logs, then switch it **On**
- **Exclude** emergency access (break-glass) admin accounts from every policy
- Name policies as `CA-{action}-{condition}` so the purpose is clear

### 3.1 Named locations

1. **Entra ID > Conditional Access > Named locations > Countries location**
2. Select only the countries where sign-in is needed for business and register them as the allowed countries location
3. For policies that need fixed company IPs, register a separate **IP ranges location**

### 3.2 Location-based policy

| Item | Setting |
|---|---|
| Users | Include: All users / Exclude: break-glass accounts |
| Target resources | All resources |
| Conditions > Locations | Include: Any network or location / Exclude: allowed countries location |
| Grant | **Block access** |

### 3.3 Compliant device policy

Access to business apps is allowed only from devices enrolled in Intune that meet compliance requirements.

| Item | Setting |
|---|---|
| Users | Target user group / Exclude: break-glass accounts |
| Target resources | Office 365 |
| Grant | **Require device to be marked as compliant** |

Compliant devices are managed by the company, so they are highly trusted. The n8n detection is aligned with this: **a compliant device on a new IP** does not trigger an alert, while a sign-in **outside the allowed countries** triggers an alert regardless of device state. (See [n8n](n8n.md#53-compliant-device-exception-rules).)

### 3.4 Sign-in block policy

A **sign-in block security group** was created for the automated response chain to add users to, together with a block policy that targets this group.

| Item | Setting |
|---|---|
| Users | Include: sign-in block security group |
| Target resources | All resources |
| Grant | **Block access** |

Blocking through a group instead of disabling the account means IT can **restore access just by removing the user from the group**, and the block history remains visible in the group membership.

---

## 4. Continuous Access Evaluation (CAE)

- CAE applies events such as a session revoke, account disablement or password change to supported services like Exchange Online, SharePoint Online and Teams **in near real time**.
- Without CAE, access can remain after a revoke until the already-issued access token expires (usually one hour).
- Its behavior is managed under **Session > Customize continuous access evaluation** in Conditional Access.

## 5. Token Protection

- Token Protection is a Conditional Access session control that **binds sign-in tokens to the device they were issued to**, so a stolen token cannot be used on another device.
- According to the Microsoft documentation, it is generally available for **native apps** (Outlook, Teams, OneDrive and others) on Windows, macOS and iOS/iPadOS. Browsers are not covered, apart from some preview scenarios.
- So the roles are split: **Token Protection covers native apps**, and **location and device policies plus n8n detection cover browser sessions**.

---

## References

- [user: revokeSignInSessions (Microsoft Graph)](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0)
- [List signIns (Microsoft Graph)](https://learn.microsoft.com/en-us/graph/api/signin-list?view=graph-rest-1.0)
- [Update user - passwordProfile (Microsoft Graph)](https://learn.microsoft.com/en-us/graph/api/user-update?view=graph-rest-1.0)
- [Add members to a group (Microsoft Graph)](https://learn.microsoft.com/en-us/graph/api/group-post-members?view=graph-rest-1.0)
- [Token protection in Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection)
