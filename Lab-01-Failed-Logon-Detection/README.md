# Lab 01 - Failed Logon Detection

## Objective

The goal of this lab was to generate failed authentication attempts in a Windows Active Directory environment and investigate the resulting security events.

## Tools Used

- Windows Server 2025
- Windows 11 Pro
- Active Directory
- Windows Event Viewer
- Wazuh SIEM
- Oracle VirtualBox

## Lab Procedure

1. Verified connectivity between the Windows endpoint and domain controller.
2. Verified that the Wazuh agent was active.
3. Generated failed login attempts using incorrect credentials.
4. Opened Windows Event Viewer to investigate authentication failures.
5. Identified relevant Windows security event IDs.
6. Filtered Wazuh alerts by Event ID 4625 and reviewed the alert details.

## Security Events Identified

| Event ID | Description |
| --- | --- |
| 4625 | Failed account logon |
| 4771 | Kerberos pre-authentication failure (earlier test) |

## Investigation

During my earlier investigation, I reviewed authentication failures and identified 192.168.56.101, which belongs to my Windows 11 endpoint. I also encountered ::ffff:192.168.56.101 and learned that this represents an IPv4-mapped IPv6 address.

When I repeated the test for the screenshots, I entered an incorrect password for the local analyst account. Event Viewer recorded Event ID 4625, and Wazuh displayed three matching authentication failure alerts across the monitored machines in the selected 24-hour window.

| Field | Value |
| --- | --- |
| Agent | WIN11-ENDPOINT (001) |
| Agent IP | 192.168.56.101 |
| Target account | analyst |
| Source IP | 127.0.0.1 (loopback) |
| Logon type | 2 (interactive) |
| Substatus | 0xC000006A (incorrect password) |
| Wazuh rule ID | 60122 |
| Rule description | Logon Failure - Unknown user or bad password |
| Rule level | 5 |

The endpoint IP and the source IP are different fields. The loopback address indicates that the recorded attempt originated locally. Wazuh mapped the alert to MITRE ATT&CK T1531 (Account Access Removal), but the test did not demonstrate actual account removal.

## Findings

- Failed authentication attempts generated Windows security events.
- Event ID 4625 indicated an unsuccessful login attempt.
- Event ID 4771 indicated a Kerberos pre-authentication failure in the earlier test.
- Wazuh collected and classified the failed logon event using rule 60122.
- The documented activity was an intentional lab test, not a confirmed attack.

## What I Learned

This lab helped me understand how Windows records authentication failures and how security analysts can investigate suspicious login activity. Repeated authentication failures can be an indicator of a brute-force attack, although additional investigation is needed to determine whether the activity is malicious.

## Screenshots

### Failed Login Attempt

Incorrect password entered for the analyst account.

![Failed Login Attempt](failed-login.png)

### Windows Event Viewer

Event ID 4625 showing the failed login details.

![Windows Event Viewer](event-4625.png)

### Wazuh Authentication Alerts

Wazuh filtered to Event ID 4625, showing three authentication failures.

![Wazuh Authentication Alerts](authentication-alerts.png)

### Alert Investigation

Expanded alert showing the endpoint, source IP and failure status.

![Alert Investigation](alert-investigation.png)

### Wazuh Detection Rule

Wazuh rule 60122 and severity level 5.

![Wazuh Detection Rule](detection-rule.png)

