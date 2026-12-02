# Session Revoke Plan

This project builds a **Session Revoke** process for a Microsoft 365 / Entra ID environment. It detects **session hijacking** quickly and cuts off stolen sessions.

| Item | Details |
|---|---|
| Goal | Detect sign-ins from unusual locations automatically, alert IT, and respond with a fixed procedure from session revoke to account recovery |
| Technology | Microsoft Entra ID (Conditional Access, CAE, Token Protection), Microsoft Graph API, Intune, n8n, MariaDB, Microsoft 365 SMTP, Teams Workflows |
| Scope | Entra ID policies, an app registration for automation, four n8n workflows, email and Teams alerts, an automated response chain |

---

## 1. What Is Session Hijacking

When a user signs in to Microsoft 365, the browser receives a **session cookie** and apps receive **access tokens and refresh tokens**. After that, the user is not asked for a password or MFA again. Access works through these tokens.

If an attacker steals the cookie or tokens, they can read the user's mail and files **without knowing the password and without passing MFA**. This is session hijacking.

| Common theft methods | Description |
|---|---|
| AiTM (Adversary-in-the-Middle) phishing | A fake site relays the real sign-in page. When the user completes MFA, the attacker captures the issued session cookie |
| Infostealer malware | Steals cookies and tokens stored in the PC's browser |
| Abandoned sessions | Someone else uses a browser session left signed in, for example on a shared PC |

**Changing the password alone is not enough.** A **session revoke** is needed to invalidate sessions that were already issued. MFA cleanup and a sign-in block must go with it, so the attacker cannot get back in.

---

## 2. Real-World Threat Cases

### Case 1. AiTM phishing against more than 10,000 organizations (reported by Microsoft, 2022)

- Microsoft reported an AiTM phishing campaign that, starting in September 2021, attempted to target **more than 10,000 organizations**.
- The attacker placed a proxy server that mimicked the Office 365 sign-in page between the user and the real sign-in page, and **captured both the password and the session cookie**. The user completed MFA normally, but the attacker used the stolen cookie to skip authentication.
- **In as little as five minutes** after stealing the session, the attacker opened Outlook on the web and searched for finance-related mail. They created an **inbox rule** that moved incoming mail to the Archive folder and marked it as read. Then they joined ongoing payment threads and attempted **payment fraud (BEC)**.

### Case 2. Multi-stage AiTM and BEC through a trusted vendor (reported by Microsoft, 2023)

- This attack targeted banking and financial services organizations. The phishing email came from the account of a **trusted vendor that had already been compromised**.
- After stealing the session cookie, the attacker **added their own phone number as an MFA method** on the victim's account. They created a rule that archived all incoming mail, then sent **more than 16,000 second-stage phishing emails** to the victim's contacts.
- Microsoft stated that **"password reset is not an effective solution"** when the sign-in session is compromised. It recommended **revoking session cookies** in addition to resetting the password, and **rolling back the MFA changes** the attacker made.

### Design criteria taken from these cases

| What the cases show | How this project responds |
|---|---|
| The attacker steals a session that already passed MFA | Add **post-sign-in anomaly detection** on top of sign-in-time blocking (Conditional Access) |
| Real damage happens within minutes of the theft | Check sign-in logs **every 5 minutes** and alert immediately |
| The attacker adds their own MFA method | **Delete all registered MFA methods** during response, then re-register |
| A password reset alone is not enough | Run **Revoke → Delete MFA → Block sign-in → Reset password** as one set |

---

## 3. The Response System

### 3.1 Defense layers

| Layer | Role | Details |
|---|---|---|
| Conditional Access (location and device based) | Blocks access from disallowed locations and unmanaged devices at sign-in | [Entra ID](EntraID.md) |
| Continuous Access Evaluation (CAE) | Applies events such as a session revoke to Exchange, SharePoint and Teams in near real time | [Entra ID](EntraID.md) |
| Token Protection | Binds tokens of supported native apps to the device, so stolen tokens cannot be replayed | [Entra ID](EntraID.md) |
| n8n sign-in monitoring | Analyzes sign-in logs on a schedule, alerts on suspicious sign-ins, and runs the response chain | [n8n](n8n.md) |

The core of this project is **building detection and response automation in an Entra ID P1 environment**, without the risk-based automatic blocking of Entra ID P2 (Identity Protection). The sign-in log API has a delay of several minutes, so n8n is not a first-line block that replaces Conditional Access. It is designed as a **second detection layer that quickly catches what Conditional Access misses**, such as a new IP inside an allowed country.

### 3.2 Overall flow

```text
 User sign-in
     │
     ▼
 Conditional Access ── location/device conditions not met ──▶ sign-in blocked
     │ passed
     ▼
 Entra sign-in logs ──(polled every 5 min)──▶ n8n sign-in log collection
                                                  │
                                                  ▼
                                   n8n Sign-in Alert & Session Revoke
                                    ├ Is the user monitored?
                                    ├ Is the country outside the allowed list?
                                    └ Is the IP new? (compliant devices excepted)
                                                  │ suspicious sign-in
                                                  ▼
                                        Email + Teams alert
                                                  │
                                                  ▼
          Session revoke → Delete MFA methods → Add to block group → Reset password
                                                  │
                                                  ▼
                          IT verifies identity and removes the block manually
```

### 3.3 Current status

| Item | Status |
|---|---|
| Location and device based Conditional Access, CAE, Token Protection | In operation |
| Suspicious sign-in detection (outside allowed countries, new IP) | In operation |
| Email and Teams alerts | In operation |
| Intune compliant device exception | In operation |
| Automated response chain (revoke, MFA deletion, sign-in block, password reset) | Built. Running in **monitoring mode** to validate alerts; IT reviews each alert and responds |

### 3.4 Build order

1. Configure location and device based Conditional Access in Entra ID → [Entra ID](EntraID.md#3-conditional-access)
2. Register an app for automation and grant Graph API permissions → [Entra ID](EntraID.md#2-app-registration-for-automation)
3. Set up the sign-in history database → [n8n](n8n.md#2-database)
4. Build the workflows for target user sync, sign-in log collection and record cleanup → [n8n](n8n.md)
5. Build the main workflow with detection, alerts and the response chain → [n8n](n8n.md#5-workflow-a-sign-in-alert-session-revoke)
6. Validate alerts in monitoring mode, then switch to actual blocking

---

## References

- [From cookie theft to BEC: Attackers use AiTM phishing sites as entry point to further financial fraud (Microsoft Security Blog, 2022-07-12)](https://www.microsoft.com/en-us/security/blog/2022/07/12/from-cookie-theft-to-bec-attackers-use-aitm-phishing-sites-as-entry-point-to-further-financial-fraud/)
- [Detecting and mitigating a multi-stage AiTM phishing and BEC campaign (Microsoft Security Blog, 2023-06-08)](https://www.microsoft.com/en-us/security/blog/2023/06/08/detecting-and-mitigating-a-multi-stage-aitm-phishing-and-bec-campaign/)
- [user: revokeSignInSessions (Microsoft Graph)](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0)
