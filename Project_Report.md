1. Introduction

This project documents the setup and customisation of an isolated cybersecurity lab using Kali Linux running as a virtual machine in Oracle VirtualBox. The lab is intended for learning defensive security, system hardening, basic network visibility, and authorised security validation.

The report is a practical record. Replace all square-bracketed fields with your own details and insert genuine screenshots from your lab wherever an evidence placeholder appears.




2. Project Objectives

• Build a repeatable cybersecurity lab environment.

• Install and verify commonly used security and network-analysis tools.

• Apply at least three defensive hardening measures.

• Validate security configurations and preserve evidence.

• Create a recovery point using a virtual-machine snapshot.

• Perform a practical network-traffic analysis activity using Wireshark.



3. Scope and Authorisation

All activities described in this report are limited to the user's own virtual machine and lab network. Do not scan, capture, or test systems or networks without explicit permission. Use synthetic or non-sensitive traffic for demonstrations. Review packet captures before sharing them publicly.




4. Lab Environment and Architecture

Host operating system: [Windows 10/11 or other]

Virtualisation platform: Oracle VirtualBox [version]

Guest operating system: Kali Linux [version]

Allocated memory: [e.g., 4 GB]

Virtual CPUs: [e.g., 2]

Virtual disk: [e.g., 40 GB]

Network mode: [NAT / Host-only / other; explain why]

Lab purpose: Network Security and SOC Fundamentals.



5. Lab Setup — Step by Step

Step 1 — Prepare the virtual machine. Open VirtualBox, select the Kali Linux VM, and verify the assigned RAM, CPU, disk, and network adapter settings. Start the VM and sign in.

Step 2 — Record system information. Open a terminal and run: whoami ; hostnamectl ; uname -a ; ip addr. Record the Kali version, hostname, current user, kernel, and network interface. Avoid publishing sensitive network details.

Step 3 — Update package information. Run: sudo apt update. Review the output and resolve any repository or connectivity errors.

Step 4 — Apply available package upgrades. Run: sudo apt full-upgrade -y. Allow the process to finish, then reboot if required.

Step 5 — Install required tools. Run: sudo apt install wireshark nmap ufw curl git -y. If a package is already installed, record that fact.

Step 6 — Verify tool installation. Run: wireshark --version ; nmap --version ; ufw --version. Capture the terminal output as evidence.

Step 7 — Create the project folders. Create folders for screenshots, reports, evidence, configuration notes, and practical activity files. Keep the report and evidence organised.



6. Security Hardening Measures

Hardening Measure 1 — Host firewall defaults. Configure UFW with: sudo ufw default deny incoming ; sudo ufw default allow outgoing ; sudo ufw enable. Before enabling a firewall on a remote machine, ensure that required management access is not blocked. For a local VM, verify that the chosen policy does not interrupt required lab connectivity.

Hardening Measure 2 — System patching. Run sudo apt update followed by sudo apt upgrade -y. Record the date and outcome. Keep the operating system and installed packages updated.

Hardening Measure 3 — User home-directory permissions. Inspect permissions with ls -ld ~. If appropriate for the lab user, apply chmod 700 ~ and verify again using ls -ld ~. This restricts access to the home directory to its owner.

Optional additional measure — Review running services and listening sockets using systemctl --type=service --state=running and sudo ss -tulpen. Do not disable services unless their purpose is understood and they are not required.



7. Configuration Validations

Validation 1 — Firewall state and policy. Run sudo ufw status verbose. Confirm that the firewall is active and that the configured default policies match the intended lab policy. Record the actual output; do not claim success if it differs.

Validation 2 — Listening network ports. Run sudo ss -tuln. Identify which services are listening and whether each is expected for the lab. Explain any unexpected listener and the corrective action, if one was safely taken.

Validation 3 — Home-directory permissions. Run ls -ld ~. If chmod 700 ~ was applied, confirm that the permission string begins with drwx------. Record the observed result.

Validation record: For each validation, write the command, expected result, actual result, Pass/Needs Attention status, date, and screenshot filename.



8. Recovery and Backup Method

Recovery method — VirtualBox snapshot. After the VM is configured and verified, shut down or safely pause the VM as appropriate. In VirtualBox, open the VM's Snapshots view and create a snapshot named CyberSecurity-Lab-Backup. Add a short description and capture the snapshot list.

Recovery procedure — If a later lab change breaks the VM, review the snapshot and restore the known-good snapshot using VirtualBox's snapshot controls. Restoring a snapshot can discard changes made after that snapshot, so preserve any needed files first. A snapshot is not a substitute for an independent backup




9. Practical Activity — Wireshark Traffic Analysis

Activity objective: Observe ordinary traffic generated by the user's own lab VM and identify basic packet metadata.

Step 1 — Start Wireshark from the Kali application menu or run wireshark in a terminal.

Step 2 — Select the active interface belonging to the lab VM and start a capture.

Step 3 — Generate a small amount of normal test traffic from the same VM, for example by running nslookup example.com. Use only a domain lookup and traffic that you are authorised to observe.

Step 4 — Apply the display filter dns to inspect DNS packets. Apply tcp to inspect TCP packets if present.

Step 5 — For selected packets, record the protocol, source and destination addresses, source and destination ports (when available), and packet length. Explain what the observed fields mean.

Step 6 — Stop the capture. Save only a sanitised sample as network_traffic.pcapng if it contains no personal, credential, or otherwise sensitive information. Otherwise, do not publish the capture; use screenshots with sensitive details obscured.

Analysis: [Describe what you observed, what DNS does, what TCP does, and any limitations of this small lab capture.]






10. Evidence and Screenshot Register

Insert your own screenshots in the spaces below. Each screenshot should be readable and should show the relevant command or application state. Do not use fabricated or copied evidence.

Evidence 01

System information — whoami, hostnamectl, uname -a, ip add


/home/arya99/Pictures/Screenshot_2026-12-05_23_18_20.png


Evidence 02

Installed tool versions — Wireshark, Nmap, UFW

/home/arya99/Pictures/Screenshot_2026-12-05_23_28_38.png

Evidence 03

Firewall hardening — UFW status verbose

/home/arya99/Pictures/Screenshot_2026-12-05_23_33_32.png

Evidence 04

System updates — update/upgrade result

/home/arya99/Pictures/Screenshot_2026-12-05_23_35_11.png

Evidence 05

Running services / listening sockets review

/home/arya99/Pictures/Screenshot_2026-12-05_23_36_51.png

Evidence 06

Validation 1 — firewall status

Evidence 07

Validation 2 — listening ports

Evidence 08

Validation 3 — home directory permissions

/home/arya99/Pictures/Screenshot_2026-12-05_23_40_41.png


Evidence 09

VirtualBox recovery snapshot

/home/arya99/Pictures/6102785925462037481.jpg

Evidence 10

Wireshark capture interface

/home/arya99/Pictures/Screenshot_2026-12-07_10_54_11.png

Evidence 11

DNS/TCP packet analysis

/home/arya99/Pictures/Screenshot_2026-12-07_10_50_37.png

/home/arya99/Pictures/Screenshot_2026-12-07_10_51_10.png




11. Results and Observations

Summarise the actual outcome of each hardening measure, each validation, the recovery snapshot, and the Wireshark activity. Note any issues encountered and how they were resolved.

Overall result: [Completed / Partially completed]

Outstanding issues: [None / describ



12. Conclusion

The project established a virtual cybersecurity learning environment and documented basic defensive configuration, validation, recovery planning, and network-traffic observation. The lab provides a controlled foundation for further learning in network security and SOC fundamentals.




13. References

• Kali Linux documentation: https://www.kali.org/docs/

• Oracle VirtualBox documentation: https://www.virtualbox.org/manual/

• Wireshark documentation: https://www.wireshark.org/docs/

• UFW manual: https://manpages.ubuntu.com/manpages/

• Nmap documentation: https://nmap.org/book/man.html


14. GitHub Submission Details

Repository name: CyberSecurity-Lab-Setup

GitHub repository URL: [Paste your repository URL]

Upload the report, relevant screenshots, configuration notes, and sanitised supporting evidence. Do not upload passwords, private keys, tokens, personal data, or sensitive packet captures.

Suggested repository structure:

CyberSecurity-Lab-Setup/

  README.md

  reports/Project_Report.docx

  reports/Project_Report.pdf

  screenshots/

  evidence/

  configs/

  practical/
