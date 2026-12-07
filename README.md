# Cyber Security Lab Setup & Hardening

## 1. Project Overview

This project focuses on building and customising a cybersecurity lab using Kali Linux in Oracle VirtualBox.

The main purpose is to understand Linux security, implement security hardening measures, validate system configurations, and perform practical network traffic analysis.

## 2. Project Objectives

- Build a customised cybersecurity lab.
- Understand Linux system security.
- Implement at least three security hardening measures.
- Validate security configurations.
- Configure a recovery method.
- Perform practical network traffic analysis.

## 3. Lab Environment

| Component | Details |
|---|---|
| Host Operating System | Windows 10/11 |
| Virtual Operating System | Kali Linux |
| Virtualization Software | Oracle VirtualBox |
| Specialisation | Network Security & SOC Fundamentals |
| Project Type | Individual Project |

## 4. Tools and Technologies

- Kali Linux
- Wireshark
- Nmap
- UFW Firewall
- Git and GitHub
- Linux Security Utilities

## 5. Security Hardening Measures

### 5.1 Firewall Configuration
Configured UFW firewall with default incoming traffic denial and outgoing traffic allowance.

### 5.2 System Updates
Updated system packages to improve security and reduce known vulnerabilities.

### 5.3 User Permission Hardening
Restricted access to the user's home directory using Linux file permissions.

## 6. Configuration Validations

1. Firewall status verification using `sudo ufw status verbose`.
2. Network listening port verification using `sudo ss -tuln`.
3. User permission verification using `ls -ld ~`.

## 7. Recovery Method

Created a VirtualBox snapshot to preserve the configured lab environment and provide a recovery point.

## 8. Practical Activity

Performed network traffic monitoring and analysis using Wireshark.

Activities included:
- DNS traffic analysis
- TCP packet inspection
- Source and destination IP observation
- Protocol identification

## 9. Project Evidence

Screenshots and supporting evidence are organised in the repository.

## 10. Conclusion

This project provides practical experience in Linux security hardening, network monitoring, configuration validation, and cybersecurity lab management.

## 11. Disclaimer

This project is intended for educational purposes and authorised security testing only.


## Reference Materials & Attachments

### Reference Materials
The following official documentation and learning resources were used during this project:

1. [Kali Linux Documentation](https://www.kali.org/docs/)
2. [UFW Documentation](https://help.ubuntu.com/community/UFW)
3. [Wireshark Documentation](https://www.wireshark.org/docs/)
4. [VirtualBox User Manual](https://www.virtualbox.org/manual/)

### Attachments
Supporting files related to the project are available below:

- Project Report
- Configuration and Validation Evidence
- Practical Activity Supporting Files

### Note
All uploaded files have been reviewed to avoid exposing passwords, private keys, API tokens, or other sensitive information.


## Project Files

- [Project Report](reports/)
- [Screenshots](screenshots/)
- [Validation Evidence](evidence/)
- [Reference Materials](reference-materials/)
- [Attachments](attachments/)
- [Configuration] (change-log.md/)
- 
## Project Status

The cybersecurity lab setup, security hardening, configuration validation, recovery planning and practical network analysis activities are documented in this repository.

## Final Submission

This repository contains the project documentation, screenshots and supporting evidence for academic evaluation.
