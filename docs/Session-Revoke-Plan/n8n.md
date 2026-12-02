# n8n Configuration

**n8n** analyzes Entra ID sign-in logs on a schedule, alerts on suspicious sign-ins, and runs a **response chain from session revoke to password reset**. The goal was to automate detection and response in an Entra ID P1 environment, without Entra ID P2 (Identity Protection).

---

## 1. Architecture

### 1.1 Components

| Component | Configuration |
|---|---|
| n8n | Self-hosted |
| Database | MariaDB on a cloud VM. Stores sign-in history, monitored users and excluded IPs |
| Microsoft Graph | Called through an app registration dedicated to security automation ([Entra ID](EntraID.md#2-app-registration-for-automation)) |
| Email alerts | Microsoft 365 SMTP (`smtp.office365.com`, 587, STARTTLS) |
| Teams alerts | Webhook based on Teams **Workflows** |

Azure Automation was also considered, but n8n was chosen because it was already running, adds no cost, and makes it easy to build and test node by node.

### 1.2 Workflows

| Workflow | Runs | Role |
|---|---|---|
| A. Sign-in Alert & Session Revoke | Webhook | Decides on suspicious sign-ins, sends alerts, runs the response chain (main) |
| B. Entra Sign-in Log | Every 5 minutes | Reads sign-in logs through the Graph API and passes them to A |
| C. Entra ID Group Sync | Daily | Syncs the monitored group to the database |
| D. Login History Cleanup | Scheduled | Deletes sign-in records older than 30 days |

```text
 [B] read sign-in logs every 5 min ──POST──▶ [A] Webhook
                                               │
                     ┌─────────────────────────┼──────────────────────┐
                     ▼                         ▼                      ▼
              monitored user?            country check           new IP check
                                               │                      │
                                               └────── Merge ─────────┘
                                                         │
                                       Email + Teams alert (Execute Once)
                                                         │
                   Session revoke → Delete MFA → Add to block group → Reset password
                                                         │
                                                 Result alert

 [C] daily group sync ──▶ target_users
 [D] scheduled cleanup ──▶ login_history
```

---

## 2. Database

A dedicated database with three tables was created for the automation.

```sql
CREATE DATABASE security_automation;
USE security_automation;

-- Sign-in history: the basis for deciding which IPs a user has used before
CREATE TABLE login_history (
  signin_id   VARCHAR(64) PRIMARY KEY,   -- Entra sign-in event ID, used to prevent duplicates
  email       VARCHAR(255) NOT NULL,
  ip          VARCHAR(64)  NOT NULL,
  country     VARCHAR(8),
  city        VARCHAR(128),
  created_at  DATETIME     NOT NULL,
  INDEX idx_email_created (email, created_at)
);

-- Monitored users (synced daily from an Entra security group)
CREATE TABLE target_users (
  user_id      VARCHAR(64) PRIMARY KEY,
  email        VARCHAR(255) NOT NULL,
  display_name VARCHAR(255)
);

-- Fixed company IPs excluded from alerts (VPN, backup lines)
CREATE TABLE vpn_whitelist (
  ip          VARCHAR(64) PRIMARY KEY,
  description VARCHAR(255)
);
```

- A database account dedicated to n8n was created, with rights to this database only.
- The database server firewall (cloud security group) allows **port 3306 only from the n8n server**.
- Before going live, past sign-in records were loaded with a one-time backfill workflow, so normal IPs were not flagged as new from day one.

---

## 3. Workflow C: Monitored Group Sync

Monitored users are managed through an Entra ID security group and synced to the database daily. Adding or removing a user only takes a group membership change.

| Step | Node | Setting |
|---|---|---|
| 1 | Schedule Trigger | Once a day |
| 2 | HTTP Request (token) | See [5.1](#51-token-request-shared) |
| 3 | HTTP Request (group members) | `GET https://graph.microsoft.com/v1.0/groups/{group ID}/members?$select=id,mail,displayName` |
| 4 | MySQL | Insert or Update into `target_users`, matched on `user_id` |

---

## 4. Workflow B: Sign-in Log Collection

| Step | Node | Setting |
|---|---|---|
| 1 | Schedule Trigger | Every **5 minutes** |
| 2 | HTTP Request (token) | See [5.1](#51-token-request-shared) |
| 3 | HTTP Request (sign-in logs) | See the request below. Looks back over the **last 15 minutes** |
| 4 | Code (Extract Login Data) | Extracts only the needed fields |
| 5 | HTTP Request | `POST`s each event to the Workflow A webhook |

**Sign-in log request**

```text
GET https://graph.microsoft.com/v1.0/auditLogs/signIns
    ?$filter=createdDateTime ge {{ $now.minus({ minutes: 15 }).toUTC().toISO() }} and status/errorCode eq 0
    &$select=id,createdDateTime,userId,userPrincipalName,userDisplayName,ipAddress,location,deviceDetail
```

- `status/errorCode eq 0` returns **successful sign-ins only**.
- `deviceDetail` is included to get the Intune compliance state as well.

**Code node (Extract Login Data)**

```javascript
const results = [];
for (const item of $input.all()) {
  for (const s of item.json.value ?? []) {
    results.push({
      json: {
        signinId: s.id,
        userId: s.userId,
        email: s.userPrincipalName,
        name: s.userDisplayName,
        ip: s.ipAddress,
        country: s.location?.countryOrRegion ?? '',
        city: s.location?.city ?? '',
        isCompliant: s.deviceDetail?.isCompliant === true,
        createdAt: s.createdDateTime,
      },
    });
  }
}
return results;
```

**Design points**

- Sign-in logs can take several minutes to appear, so the query looks back **further (15 minutes) than the run interval (5 minutes)** to avoid missing events.
- Because the same sign-in can be read more than once, records are written with **Insert or Update** on `signin_id` to prevent duplicates.
- At first an external GeoIP service looked up the country. This was replaced with the `location` field of the Graph sign-in log, which removed the external call and aligns the criteria with the location Microsoft determined.

---

## 5. Workflow A: Sign-in Alert & Session Revoke

### 5.1 Token Request (Shared)

| Item | Setting |
|---|---|
| Method | `POST` |
| URL | `https://login.microsoftonline.com/{Tenant ID}/oauth2/v2.0/token` |
| Body Content Type | `Form Urlencoded` |
| Body | `grant_type`=`client_credentials`, `client_id`, `client_secret`, `scope`=`https://graph.microsoft.com/.default` |

Headers on the Graph call nodes that follow:

| Name | Value |
|---|---|
| `Authorization` | `Bearer {{ $('Get Token').item.json.access_token }}` |
| `Content-Type` | `application/json` |

### 5.2 Decision Logic

| Step | Node | Setting |
|---|---|---|
| 1 | Webhook | `POST`, receives sign-in events from Workflow B |
| 2 | MySQL (DB Table Check) | Checks whether the user is monitored and whether the IP is excluded |
| 3 | IF | Stops if the user is not monitored or the IP is excluded |
| 4 | Code (Country IP Check) | Routes to the country path if the country is not on the allowed list |
| 5 | MySQL (Stored IP List Check) | Reads the user's IPs from the last 30 days |
| 6 | Code (New Location Check) | Decides whether the IP is new (with the compliant exception) |
| 7 | IF (New Location) | Goes to the alert path if `isNewLocation` is true |
| 8 | MySQL (Insert or Update) | Writes every event to `login_history`, whether or not it alerted |

**DB Table Check query**

```sql
SELECT
  (SELECT COUNT(*) FROM target_users  WHERE email = '{{ $json.body.email }}') AS isMember,
  (SELECT COUNT(*) FROM vpn_whitelist WHERE ip    = '{{ $json.body.ip }}')    AS isWhitelisted;
```

**Stored IP List Check query**

```sql
SELECT DISTINCT ip FROM login_history
WHERE email = '{{ $('Webhook').item.json.body.email }}'
  AND created_at >= NOW() - INTERVAL 30 DAY;
```

**New Location Check code**

```javascript
const body = $('Webhook').first().json.body;
const knownIps = $('Stored IP List Check').all().map(r => r.json.ip);

// Intune compliant devices are excluded from the "new IP" decision
if (body.isCompliant === true) {
  return [{ json: { ...body, isNewLocation: false } }];
}

return [{ json: { ...body, isNewLocation: !knownIps.includes(body.ip) } }];
```

### 5.3 Compliant Device Exception Rules

| Sign-in condition | Alert |
|---|---|
| Compliant device + new IP inside an allowed country | None |
| Compliant device + outside the allowed countries | **Sent** |
| Non-compliant device + new IP | **Sent** |
| Non-compliant device + outside the allowed countries | **Sent** |

The country check always applies, regardless of device state. Only the new IP check makes an exception for compliant devices. This reduces alerts for normal use, such as signing in from a company-managed device while travelling or on a new network, without missing sign-ins from abroad.

### 5.4 Alerts

| Step | Node | Setting |
|---|---|---|
| 1 | Merge | Combines the results of the country path and the new IP path |
| 2 | Send Email (SMTP) | Sends to the IT alert mailbox. **Execute Once** on |
| 3 | HTTP Request (Teams Alert) | Sends an Adaptive Card to the Teams Workflows webhook. **Execute Once** on |

**Email subject**

```text
[Sign-in Alert] {{ $('Webhook').item.json.body.email }} - {{ $('Webhook').item.json.body.country }} / {{ $('Webhook').item.json.body.city }}
```

**Teams Adaptive Card body**

```json
{
  "type": "message",
  "attachments": [
    {
      "contentType": "application/vnd.microsoft.card.adaptive",
      "content": {
        "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
        "type": "AdaptiveCard",
        "version": "1.4",
        "body": [
          { "type": "TextBlock", "text": "Sign-in Alert", "weight": "Bolder", "size": "Medium", "color": "Attention" },
          {
            "type": "FactSet",
            "facts": [
              { "title": "User",      "value": "{{ $('Webhook').item.json.body.email }}" },
              { "title": "IP",        "value": "{{ $('Webhook').item.json.body.ip }}" },
              { "title": "Location",  "value": "{{ $('Webhook').item.json.body.country }} / {{ $('Webhook').item.json.body.city }}" },
              { "title": "Compliant", "value": "{{ $('Webhook').item.json.body.isCompliant }}" }
            ]
          }
        ]
      }
    }
  ]
}
```

**Creating the Teams webhook**

The old Teams Office 365 Connector (Incoming Webhook) was retired and started returning `403 Forbidden`, so it was replaced with a Workflows-based webhook.

1. In the alert channel, open **… > Workflows**
2. Choose the template **Send webhook alerts to a channel**
3. Select the team and channel, create it, and put the issued webhook URL in the Teams Alert node
4. Send a test call and check the response code and the channel message

### 5.5 Response Chain

When a sign-in is judged suspicious, the steps below run in order. **Execute Once** is on for every node except `Delete MFA Methods`, which deletes MFA methods one item at a time.

| Step | Node | Request |
|---|---|---|
| 1 | Session Revoke | `POST /v1.0/users/{email}/revokeSignInSessions` |
| 2 | Get MFA Methods | `GET /v1.0/users/{email}/authentication/methods` |
| 3 | MFA Method Filter (Code) | Builds the list to delete and extracts the registered phone number |
| 4 | Delete MFA Methods | `DELETE` by method type |
| 5 | Add to Block Group | `POST /v1.0/groups/{block group ID}/members/$ref` |
| 6 | Generate Password (Code) | Generates a random temporary password |
| 7 | Password Reset | `PATCH /v1.0/users/{email}` |
| 8 | Result Alert | Sends the result to IT by email and Teams |

**MFA Method Filter code**

```javascript
// @odata.type → delete API path
const pathByType = {
  '#microsoft.graph.phoneAuthenticationMethod': 'phoneMethods',
  '#microsoft.graph.microsoftAuthenticatorAuthenticationMethod': 'microsoftAuthenticatorMethods',
  '#microsoft.graph.windowsHelloForBusinessAuthenticationMethod': 'windowsHelloForBusinessMethods',
  '#microsoft.graph.fido2AuthenticationMethod': 'fido2Methods',
  '#microsoft.graph.softwareOathAuthenticationMethod': 'softwareOathMethods',
  '#microsoft.graph.emailAuthenticationMethod': 'emailMethods',
};

const email = $('Webhook').first().json.body.email;
const methods = $input.first().json.value ?? [];

// Record the registered phone numbers before deletion and include them in the IT alert (for identity checks)
const phones = methods
  .filter(m => m['@odata.type'] === '#microsoft.graph.phoneAuthenticationMethod')
  .map(m => m.phoneNumber);

// The password method (passwordMethods) is not deleted
return methods
  .filter(m => pathByType[m['@odata.type']])
  .map(m => ({
    json: {
      email,
      phones,
      deleteUrl: `https://graph.microsoft.com/v1.0/users/${email}/authentication/${pathByType[m['@odata.type']]}/${m.id}`,
    },
  }));
```

The `Delete MFA Methods` node runs `DELETE {{ $json.deleteUrl }}` for each item. According to the Microsoft documentation, a phone number that is the user's **default MFA method** may not be deletable through the API. So this node is set to continue to the next step on errors (**On Error: Continue**), and IT checks any remaining methods.

**Add to Block Group body**

```json
{ "@odata.id": "https://graph.microsoft.com/v1.0/directoryObjects/{{ $('Webhook').item.json.body.userId }}" }
```

**Generate Password code**

```javascript
const crypto = require('crypto');
const sets = ['ABCDEFGHJKLMNPQRSTUVWXYZ', 'abcdefghijkmnpqrstuvwxyz', '23456789', '!@#$%^&*'];
const all = sets.join('');
const pick = s => s[crypto.randomInt(s.length)];

// 16 characters, with at least one character of each type
const chars = sets.map(pick);
while (chars.length < 16) chars.push(pick(all));

// Fisher-Yates shuffle
for (let i = chars.length - 1; i > 0; i--) {
  const j = crypto.randomInt(i + 1);
  [chars[i], chars[j]] = [chars[j], chars[i]];
}

return [{ json: { tempPassword: chars.join('') } }];
```

The n8n environment variable `NODE_FUNCTION_ALLOW_BUILTIN=crypto` is set so the Code node can use the `crypto` module.

**Password Reset body**

```json
{
  "passwordProfile": {
    "password": "{{ $json.tempPassword }}",
    "forceChangePasswordNextSignIn": true
  }
}
```

### 5.6 Removing the Block and Recovering the Account

- **Removal from the block group is done manually by IT** after verifying the user's identity.
- IT delivers the temporary password through a verified channel. The user changes the password at first sign-in and re-registers MFA.
- Using a TAP (Temporary Access Pass) for MFA re-registration was also considered. However, self-service password reset (SSPR) is not used and the VPN also signs in through Entra ID SSO, so users have no way to recover on their own. The decision was for **IT to deliver the password directly**.

---

## 6. Monitoring Mode

New detection logic is not used for blocking right away. It is validated in **monitoring mode** first.

1. Duplicate the alert nodes and prefix their names with `[Monitoring]`
2. Connect the Merge node output directly to the `[Monitoring]` alert nodes and disconnect the response chain
3. Alerts are actually sent, but revoke, MFA deletion and password reset do not run
4. IT reviews each alert and acts through the [manual procedure](EntraID.md#1-manual-session-revoke-procedure) when needed
5. Once false positives are low enough, reconnect to the response chain to turn on automatic blocking

---

## 7. Workflow D: Sign-in Record Cleanup

| Step | Node | Setting |
|---|---|---|
| 1 | Schedule Trigger | Runs on a schedule (early morning) |
| 2 | MySQL (Execute a SQL query) | Query below |

```sql
DELETE FROM login_history
WHERE created_at < NOW() - INTERVAL 30 DAY;
```

The retention period matches the new IP lookback period (30 days). If it were shorter, normal IPs would be flagged as new.

---

## 8. Problems Solved During the Build

| Problem | Cause | Fix |
|---|---|---|
| Alert emails sent twice | The Merge node combined two paths into two items, and the next node ran once per item | **Execute Once** on the alert and response nodes |
| Workflow ran several times | Same cause; the response chain repeated | **Execute Once** on all response chain nodes |
| Database `Duplicate entry` error | Two paths inserted the same `signin_id` at the same time | **Insert or Update**, matched on `signin_id` |
| Repeated alerts from one session | Entra writes several sign-in records for one sign-in, but the alert path did not write a record | Connected the alert path to the `login_history` write node as well |
| Session revoke called without a token | The header name was not `Authorization`, and the token node name reference did not match | Fixed the header name and aligned the node name references |
| Email subject sent as a raw expression | Three braces were typed, as in `{{{` | Fixed to two braces, `{{ }}` |
| Teams alert `403 Forbidden` | Office 365 Connector retired | Replaced with a Teams Workflows webhook |
| Node errors after removing the external GeoIP lookup | Other nodes still referenced the deleted node | Updated all references to `$('Webhook').item.json.body.country/city` |

---

## 9. Operating Principles

- **Build one node at a time and verify each step.** Test with a real test account and webhook mock data, running the whole workflow with **Execute workflow**.
- **Validate new logic in monitoring mode first**, then apply it to actual blocking.
- **Write every sign-in event to `login_history`**, whether or not it triggered an alert.
- Use **Insert or Update on a unique field** by default, to handle concurrent runs.
- Turn on **Execute Once** by default for nodes after a Merge.
