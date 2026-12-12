# Lab 03 - Network Intrusion Detection

**Objective**

The goal of this lab was to analyze network traffic using Wireshark and configure Suricata to detect ICMP traffic in a controlled home lab environment.

**Tools Used**

- Wireshark
- Suricata
- Windows 11 Pro
- Ubuntu Server
- Oracle VirtualBox

**Lab Procedure**

1. Verified network connectivity between the Windows endpoint and Ubuntu server.
2. Captured ICMP echo requests and replies using Wireshark.
3. Analyzed TCP communication between the Windows endpoint and Wazuh server.
4. Started a temporary HTTP server to observe the TCP three-way handshake.
5. Configured a custom Suricata rule to detect ICMP echo requests.
6. Generated test traffic and reviewed the resulting Suricata alerts.

**Detection Results**

| Category | Result |
|---|---|
| Source IP | 192.168.56.101 |
| Destination IP | 192.168.56.10 |
| Protocol Detected | ICMP |
| Suricata Signature ID | 1000001 |
| Alert Priority | 3 |
| Alert Description | SOC Lab 03 - ICMP Ping Detected |

**Screenshots**

ICMP Traffic Analysis

![ICMP Traffic](wireshark-icmp.png)

Wazuh TCP Communication

![TCP Traffic](wireshark-wazuh-tcp.png)

HTTP Connection and TCP Handshake

![HTTP Traffic](wireshark-http.webp)

Suricata Custom Detection Rule

![Custom Rule](suricata-custom-rule.png)

Suricata Generated Alerts

![Suricata Alerts](suricata-alerts.png)

**Conclusion**

This lab helped me understand how network traffic is captured and analyzed using Wireshark and how custom Suricata rules generate alerts. I successfully identified ICMP traffic, analyzed TCP connections, and generated alerts using controlled test traffic.
