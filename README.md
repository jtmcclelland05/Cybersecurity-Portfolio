# Lab 02 - Endpoint Malware Detection

**Objective**

The goal of this lab was to test endpoint malware detection using Microsoft Defender and investigate the resulting alerts in Wazuh.

**Tools Used**

- Windows 11 Pro
- Microsoft Defender
- Wazuh SIEM
- EICAR Test File
- Oracle VirtualBox

**Lab Procedure**

1. Verified that the Windows endpoint was connected to Wazuh.
2. Introduced an EICAR test file on the Windows endpoint.
3. Observed Microsoft Defender detect and quarantine the file.
4. Reviewed the security alerts generated in Wazuh.
5. Identified the corresponding detection rule and malware classification.

**Detection Results**

| Category | Result |
|---|---|
| Threat Name | Virus:DOS/EICAR_Test_File |
| Security Tool | Microsoft Defender |
| Windows Event ID | 1117 |
| Wazuh Rule ID | 62124 |
| Action Taken | Quarantined |

**Screenshots**

EICAR Detection in Wazuh

![EICAR Detection](wazuh-eicar-detection.webp)

Microsoft Defender Quarantine Action

![Quarantine Action](wazuh-eicar-quarantine.webp)

Wazuh Detection Rule

![Wazuh Rule](wazuh-eicar-rule.webp)

**Conclusion**

This lab helped me understand how endpoint security tools detect threats and how a SIEM collects security alerts for further investigation. I successfully observed Microsoft Defender detect a harmless test file and reviewed the corresponding activity in Wazuh.
