# Lab 5: TryHackMe Walkthrough — Pickle Rick

*Author:* Noor Hakim Akmal Bin Hasarin  
*Course:* Bachelor of Cybersecurity Technology with Honours (UniKL MIIT)  

---

## 1. Target Information

* *Machine / Room Name:* Pickle Rick (Pickle Rick v2)
* *Platform:* TryHackMe
* *Room URL:* https://tryhackme.com/room/picklerick
* *Target IP Address:* 10.49.176.26
* *Difficulty:* Easy
* *Objective:* Exploit vulnerabilities in the target web application to gain initial shell/command access, escalate privileges to root, and retrieve the three secret ingredients (flags).

---

## 2. Methodology Used

This penetration test followed a structured four-phase ethical hacking methodology:

1. *Reconnaissance & Scanning:* Network port scanning and service enumeration using nmap to identify open ports and running services.
2. *Web Enumeration:* Inspecting client-side HTML source code and brute-forcing hidden web directories/files using gobuster to uncover credentials and entry points.
3. *Exploitation (Command Injection):* Authenticating into the web portal and leveraging OS command execution via the built-in Command Panel (bypassing blacklisted commands like cat) to retrieve user-level flags.
4. *Privilege Escalation:* Auditing sudo permissions (sudo -l) to identify misconfigured root privileges (NOPASSWD: ALL) and extracting the final root flag.

---

## 3. Step-by-Step Walkthrough & Evidence

### Phase 1: Reconnaissance & Scanning

An Nmap service and default script scan was executed against the target machine (10.49.176.26) to identify exposed services:

```bash
nmap -sC -sV -oN nmap_scan.txt 10.49.176.26
