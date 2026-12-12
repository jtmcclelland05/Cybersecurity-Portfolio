# SOC Home Lab Setup

## Overview

I built this home lab using VirtualBox to gain hands-on experience with SOC operations. I configured an Active Directory domain, connected a Windows 11 endpoint, and deployed Wazuh to monitor and investigate security events

## Virtual Machines

| Machine | Operating System | IP Address | Purpose |
| --- | --- | --- | --- |
| DC01 | Windows Server 2025 | 192.168.56.20 | Active Directory and DNS |
| WIN11-ENDPOINT | Windows 11 Pro | 192.168.56.101 | Endpoint monitoring and security testing |
| Wazuh Server | Ubuntu Server | 192.168.56.10 | SIEM and security monitoring |

## Network Configuration

- Virtualization platform: Oracle VirtualBox
- Network type: Host-only (lab network)
- Subnet: 192.168.56.0/24
- Subnet mask: 255.255.255.0
- Active Directory domain: corp.lab.test

## Security Tools

- Wazuh - Security monitoring and log analysis
- Microsoft Defender - Endpoint protection
- Wireshark - Network packet analysis
- Suricata - Network intrusion detection
- Windows Event Viewer - Windows security event analysis

## Lab Capabilities

- Monitor failed authentication attempts
- Investigate Windows security events
- Detect and analyze endpoint malware alerts
- Capture and inspect network traffic
- Generate network intrusion detection alerts

## Network Architecture

The three virtual machines communicate over the host-only lab network. A network diagram will be added later.

## Home Lab Screenshots

### VirtualBox Environment

All three virtual machines running in Oracle VirtualBox.

![VirtualBox Environment](virtualbox-environment.png)

### Active Directory

The corp.lab.test domain and test user account.

![Active Directory](active-directory.png)

### Domain-Joined Endpoint

Windows 11 endpoint joined to corp.lab.test.

![Domain-Joined Endpoint](domain-joined-endpoint.png)

### Host-only Network

Host-only adapter configured for 192.168.56.0/24.

![Host-only Network](network-configuration.png)

### Wazuh Agent Monitoring

Windows 11 agent active; DC01 disconnected while not running.

![Wazuh Agent Monitoring](wazuh-active-agent.png)

### Wazuh Security Dashboard

Security alerts, authentication events and MITRE ATT&CK classifications.

![Wazuh Security Dashboard](wazuh-dashboard.png)
