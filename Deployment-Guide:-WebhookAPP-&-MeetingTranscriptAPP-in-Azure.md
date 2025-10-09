# 🚀 Deployment Guide: WebhookAPP & MeetingTranscriptAPP in Azure

This guide walks you through registering and configuring two Azure AD applications — **WebhookAPP** and **MeetingTranscriptAPP** — with the necessary Microsoft Graph API permissions and access policies.

---

## 📋 Table of Contents

1. Prerequisites  
2. Register the Applications in Azure  
3. Configure API Permissions  
4. Configure Online Meeting Application Access Policy (for MeetingTranscriptAPP)  
5. Grant Admin Consent  
6. Validation and Testing  

---

## ✅ 1. Prerequisites

- Azure Active Directory Global Admin access  
- Microsoft Teams E5 (or equivalent) license  
- Access to [Azure Portal](https://portal.azure.com)  
- PowerShell installed (for Teams module)  

---

## 🆕 2. Register Two Applications

You will create:

- `WebhookAPP`
- `MeetingTranscriptAPP`

### Steps (repeat for both apps):

1. Go to [Azure Portal](https://portal.azure.com)  
2. Navigate to **Azure Active Directory > App registrations**  
3. Click **+ New registration**  
4. Name the app (`WebhookAPP` or `MeetingTranscriptAPP`)  
5. Choose **Accounts in this organizational directory only**  
6. Leave Redirect URI empty (can be added later)  
7. Click **Register**

---

## 🔐 3. Configure API Permissions

Apply the **same** permissions to both applications as shown below.

### Microsoft Graph Permissions Required:

| Type        | Permission Name                         | Description                                   |
|-------------|------------------------------------------|-----------------------------------------------|
| Delegated   | Calendars.Read                          | Read user calendars                           |
| Application | Calendars.Read                          | Read all calendars                            |
| Application | Calendars.ReadBasic.All                 | Read basic calendar details                   |
| Application | Calendars.ReadWrite                     | Read and write calendars                      |
| Application | CallRecords.Read.All                    | Read all call records                         |
| Delegated   | email                                   | View users' email address                     |
| Application | Files.ReadWrite.All                     | Read and write files in all site collections  |
| Delegated   | offline_access                          | Maintain access to data                       |
| Application | OnlineMeetingArtifact.Read.All          | Read meeting artifacts                        |
| Delegated   | OnlineMeetings.Read                     | Read user’s meetings                          |
| Application | OnlineMeetings.Read.All                 | Read all meeting details                      |
| Delegated   | OnlineMeetings.ReadWrite                | Read/write user meetings                      |
| Application | OnlineMeetings.ReadWrite.All            | Read/write all meetings                       |
| Delegated   | OnlineMeetingTranscript.Read.All        | Read all transcripts (Delegated)              |
| Application | OnlineMeetingTranscript.Read.All        | Read all transcripts (Application)            |
| Delegated   | openid                                  | Sign in users                                 |
| Delegated   | profile                                 | View basic profile                            |
| Application | Sites.ReadWrite.All                     | Read/write all site items                     |
| Delegated   | User.Read                               | Sign in and read user profile                 |
| Application | User.Read.All                           | Read all users' full profiles                 |

### How to Add:

1. Go to **API Permissions**  
2. Click **+ Add a permission**  
3. Select **Microsoft Graph**  
4. Choose **Delegated** or **Application** and select required permissions  
5. Click **Add permissions**  
6. After all permissions are added, click **Grant admin consent**

---

## ⚙️ 4. Configure Application Access Policy (MeetingTranscriptAPP Only)

Reference: [Configure access to online meetings](https://learn.microsoft.com/en-us/graph/cloud-communication-online-meeting-application-access-policy)

### 4.2 Sign In to Teams PowerShell

```powershell
Connect-MicrosoftTeams
```

### 4.3 Create Application Access Policy

Replace `<APP_CLIENT_ID>` with the **Application (client) ID** of MeetingTranscriptAPP:

```powershell
New-CsApplicationAccessPolicy -Identity "MeetingTranscriptPolicy" -AppIds "<APP_CLIENT_ID>" -Description "Policy for MeetingTranscriptAPP"
```

### 4.4 Assign the Policy to Users or Groups

```powershell
Grant-CsApplicationAccessPolicy -PolicyName "MeetingTranscriptPolicy" -Identity user@example.com
```

> **Note:** Only users assigned this policy will allow MeetingTranscriptAPP to access their meeting data via Microsoft Graph API.

---

## ✅ 5. Grant Admin Consent

For both applications:

1. Go to **API permissions** in Azure Portal  
2. Click **"Grant admin consent for {Tenant}"**  
3. Confirm the action when prompted

This step ensures that all application permissions (including those requiring admin approval) are active and available for the app.

---

## 🔍 6. Validation and Testing

You can test access using [Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer) or Postman.

### Example API Call

```http
GET https://graph.microsoft.com/v1.0/users/{userId}/onlineMeetings
Authorization: Bearer {access_token}
```

Replace `{userId}` and `{access_token}` with valid values.

**Expected Result:**  
If everything is set up correctly, the response will contain meeting details associated with the user.

---

## 📚 References

- [Register an application](https://learn.microsoft.com/en-us/graph/auth-register-app-v2)  
- [Microsoft Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference)  
- [Configure access to online meetings](https://learn.microsoft.com/en-us/graph/cloud-communication-online-meeting-application-access-policy)  
- [Microsoft Teams PowerShell documentation](https://learn.microsoft.com/en-us/powershell/teams/overview)

---

