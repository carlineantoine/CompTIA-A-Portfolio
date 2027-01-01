# Network Ports and Protocols Troubleshooting Lab

## Project Overview

## Project Infographic

![Network Ports Troubleshooting Lab Infographic](./Network%20Ports%20Troubleshooting%20Lab%20Infographic.png)

This beginner-level project demonstrates an understanding of common network protocols, their port numbers, and their roles in everyday IT support.

The project is based on CompTIA A+ Network Ports and Protocols study.

## Learning Objectives
- Identify common network protocols and port numbers.
- Understand the difference between TCP and UDP where covered.
- Recognize protocols used for email, web access, remote access, and file sharing.
- Apply protocol knowledge to basic help desk scenarios.

## Protocol Reference

| Protocol | Port | Purpose |
|---|---|---|
| FTP | TCP 20/21 | File transfer |
| SSH | TCP 22 | Secure remote command-line access |
| Telnet | TCP 23 | Unencrypted remote command-line access |
| SMTP | TCP 25 | Sending email |
| DNS | UDP 53 | Domain name resolution |
| DHCP | UDP 67/68 | Automatic IP configuration |
| HTTP | TCP 80 | Unencrypted web traffic |
| POP3 | TCP 110 | Retrieving email |
| IMAP | TCP 143 | Email retrieval and synchronization |
| NetBIOS | UDP 137 / TCP 139 | Name service and sessions |
| LDAP | TCP 389 | Directory services |
| HTTPS | TCP 443 | Encrypted web traffic |
| SMB | TCP 445 | Windows file and printer sharing |
| RDP | TCP 3389 | Remote Windows desktop access |

## Help Desk Scenarios

### Scenario 1: Shared Folder Access
An employee cannot access a shared Windows folder.

- Protocol to investigate: SMB
- Port: TCP 445

### Scenario 2: Remote Desktop
A technician needs to remotely control a Windows computer.

- Protocol: RDP
- Port: TCP 3389

### Scenario 3: Website Name Resolution
A website can be accessed by IP address but not by its domain name.

- Service to investigate: DNS
- Port: UDP 53

### Scenario 4: Secure Remote Linux Access
A technician needs encrypted command-line access to an Ubuntu computer.

- Protocol: SSH
- Port: TCP 22

## Key Comparisons
- SSH vs. Telnet: encrypted versus unencrypted remote command-line access.
- HTTP vs. HTTPS: unencrypted versus encrypted web traffic.
- POP3 vs. IMAP: email retrieval versus retrieval with synchronization.
- FTP vs. SMB: file transfer versus shared network folders and printers.

## Skills Practiced
- Network protocol identification
- Port number recognition
- Basic help desk troubleshooting
- Windows network service concepts
- Technical documentation

## Project Disclaimer
This is an educational documentation-based lab. The scenarios are simulated and do not represent work performed on a company network.
