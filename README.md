# Lab 5: TryHackMe Walkthrough — Pickle Rick

*Name:* Noor Hakim Akmal Bin Hasarin  
*Class:* L01-B03

---

## 1. Target Information

* *Machine / Room Name:* Pickle Rick 
* *Platform:* TryHackMe
* *Room URL:* https://tryhackme.com/room/picklerick
* *Target IP Address:* 10.49.176.26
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

## command
nmap -sC -sV -oN nmap_scan.txt 10.49.176.26

## Findings

Port 22/tcp (SSH): OpenSSH 8.2p1 Ubuntu

Port 80/tcp (HTTP): Apache httpd 2.4.41 (Ubuntu) — Page Title: Rick is sup4r cool

<img width="1917" height="1013" alt="Nmap" src="https://github.com/user-attachments/assets/90002dea-651e-4b49-9099-cef11dbd6561" />

