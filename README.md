# Incident Response Report: Phishing, Malware, and Account Compromise Simulation

---

Platforms and Tools Leveraged
- Windows 10 Virtual Machine
- Microsoft Defender for Endpoint
- Microsoft Sentinel (SIEM)
- Kusto Query Language (KQL)
- Azure Active Directory Logs
- Event Viewer

---

Scenario
The security team received multiple alerts within a short time window:

1. A user reported a suspicious email requesting password verification.
2. Endpoint telemetry showed unusual process execution on the same device.
3. Azure AD logs revealed failed login attempts followed by a successful login from an unfamiliar IP address.

The objective was to determine:

- Whether credentials were compromised  
- Whether malware execution occurred  
- Whether lateral movement or persistence was established  
- The overall scope and impact of the incident  

If confirmed, containment and remediation actions were to be initiated immediately.

---

High-Level Investigation Plan

- Review email-related logs and user report
- Check authentication logs for suspicious login behavior
- Review endpoint process activity
- Investigate file system changes
- Analyze outbound network connections
- Build a full timeline of events
- Contain, eradicate, and document findings

---

Steps Taken

---

1. Email Investigation (Phishing Detection)

The user reported receiving a password reset email that appeared legitimate but originated from an external domain.

Indicators observed:

- Suspicious sender domain
- Embedded hyperlink redirecting to a credential harvesting page
- Mismatch between display name and actual sender address

**Query Used**

```kql
EmailEvents
| where RecipientEmailAddress == "kingeze@tech.com"
| where Subject contains "Pa$$word"
| project Timestamp, SenderFromAddress, Subject, ThreatTypes, DeliveryAction
| order by Timestamp desc
```

**Finding:**  
The email was delivered successfully and not blocked by filtering policies.

---

2. Authentication Log Review (Account Compromise Detection)

After reviewing Azure AD logs, multiple failed login attempts were discovered, followed by a successful login from an IP address outside the user’s normal geographic location.

Query Used

```kql
SigninLogs
| where UserPrincipalName == "kingeze@tech.com"
| where ResultType != 0
| project TimeGenerated, IPAddress, Location, ResultType
| order by TimeGenerated desc
```

Followed by:

```kql
SigninLogs
| where UserPrincipalName == "kingeze@tech.com"
| where ResultType == 0
| project TimeGenerated, IPAddress, Location, ConditionalAccessStatus
```

**Finding:**  
Successful login occurred shortly after multiple failed attempts from a foreign IP address.

**Conclusion:**  
Credentials were likely exposed via phishing.

---

3. Endpoint Investigation (Malware Execution)

Endpoint telemetry showed suspicious process execution on the user’s device.

Query Used

```kql
DeviceProcessEvents
| where DeviceName == "finance-workstation"
| where InitiatingProcessAccountName == "employee"
| project Timestamp, FileName, ProcessCommandLine, FolderPath
| order by Timestamp desc
```

**Findings:**

- Suspicious PowerShell execution
- Encoded command line arguments
- Execution shortly after phishing email interaction

This indicated post-compromise activity.

---

4. File System Investigation

We searched for unusual file creation events around the time of compromise.

```kql
DeviceFileEvents
| where DeviceName == "finance-workstation"
| where Timestamp between (datetime(2025-11-10T14:00:00Z) .. datetime(2025-11-10T15:00:00Z))
| project Timestamp, FileName, FolderPath, ActionType
| order by Timestamp desc
```

**Findings:**

- Temporary files created in AppData directory
- Suspicious executable dropped in user profile path

---

5. Network Activity Review

We analyzed outbound network connections initiated by suspicious processes.

```kql
DeviceNetworkEvents
| where DeviceName == "finance-workstation"
| where InitiatingProcessFileName in ("powershell.exe", "cmd.exe")
| project Timestamp, RemoteIP, RemotePort, RemoteUrl, InitiatingProcessFileName
| order by Timestamp desc
```

**Findings:**

- Outbound connections to previously unseen IP addresses
- Encrypted communication over port 443
- Connection timing aligned with suspicious process execution

---

Chronological Event Timeline

1. Phishing Email Delivered
- **Timestamp:** 2025-11-10T14:02:11Z
- **Event:** Password reset phishing email delivered.
- **Action:** User clicked embedded link.

2. Credential Harvesting
- **Timestamp:** 2025-11-10T14:04:33Z
- **Event:** Login attempt submitted to malicious site.
- **Action:** Credentials likely exposed.

3. Suspicious Login Activity
- **Timestamp:** 2025-11-10T14:06:52Z
- **Event:** Multiple failed login attempts from foreign IP.
- **Followed by:** Successful authentication.

4. Suspicious PowerShell Execution
- **Timestamp:** 2025-11-10T14:09:18Z
- **Event:** Encoded PowerShell command executed.
- **Action:** Possible payload download.

5. Malicious Network Communication
- **Timestamp:** 2025-11-10T14:10:02Z
- **Event:** Outbound connection established to unknown IP.
- **Action:** Potential command-and-control communication.

---

Containment Actions

- User account disabled
- Password reset enforced
- Active sessions revoked
- Endpoint isolated from network
- Malicious IP blocked at firewall
- Conditional Access policy reviewed

---

Eradication

- Suspicious executables removed
- Scheduled tasks reviewed and cleared
- Persistence mechanisms checked
- System scanned with endpoint protection tools

---

Recovery

- Device reimaged
- User credentials reissued
- MFA reconfigured
- System monitoring heightened for 72 hours

No further malicious activity observed post-remediation.

---

Root Cause

Primary cause: Successful phishing attack leading to credential compromise.

Secondary impact: Malicious PowerShell execution resulting in outbound network communication.

---

Summary

The investigation confirmed:

- A phishing email successfully bypassed filtering.
- User credentials were compromised.
- Suspicious PowerShell activity occurred post-login.
- Outbound communication suggested possible command-and-control activity.

Prompt detection and containment prevented lateral movement and broader organizational impact.

---

Response Outcome

- Incident contained within one endpoint.
- No additional accounts impacted.
- Detection gaps identified in email filtering.
- User awareness training recommended.

---

Author
Nnabuife Eze  

---

Final Notes

This project represents a structured, end-to-end incident response simulation intended to reflect real-world SOC operations. It demonstrates both technical capability and professional documentation standards.

If you are reviewing this repository for hiring or collaboration purposes, feedback and discussion are welcome.
