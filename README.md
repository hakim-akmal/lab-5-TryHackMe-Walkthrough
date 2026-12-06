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

### command
nmap -sC -sV -oN nmap_scan.txt 10.49.176.26

### Findings

Port 22/tcp (SSH): OpenSSH 8.2p1 Ubuntu

Port 80/tcp (HTTP): Apache httpd 2.4.41 (Ubuntu) — Page Title: Rick is sup4r cool

<img width="1917" height="1013" alt="Nmap" src="https://github.com/user-attachments/assets/90002dea-651e-4b49-9099-cef11dbd6561" />

## Web Enumeration

### HTML Source Code Inspection (Finding Username):

Navigating to http://10.49.176.26 and inspecting the page source (Ctrl + U) revealed a hidden HTML comment left by the developer containing a valid username: R1ckRul3s

<img width="1917" height="1013" alt="username" src="https://github.com/user-attachments/assets/f1344349-d25e-4813-8e8f-dd8f640c70ed" />

### Directory Brute-Forcing & robots.txt (Finding Password):

gobuster was used to enumerate hidden files and directories on the Apache web server:

### command
gobuster dir -u [http://10.49.176.26](http://10.49.176.26) -w /usr/share/wordlists/dirb/common.txt -x php,txt,html

### Findings

/login.php (Status: 200) — Administrative login portal

/robots.txt (Status: 200) — Crawling exclusion file

<img width="1917" height="1003" alt="enemuration" src="https://github.com/user-attachments/assets/d934398d-51c2-476f-8b4b-bbb7e1a0a972" />

Accessing http://10.49.176.26/robots.txt revealed a single string (Wubbalubbadubdub), which served as the password for the login portal

Password: Wubbalubbadubdub

<img width="1916" height="1017" alt="password" src="https://github.com/user-attachments/assets/d3f5ad0e-310f-4b5e-951d-d237d0e07e33" />

## Exploitation (Command Execution & User Flags)

### Portal Authentication:

Using the discovered credentials (R1ckRul3s / Wubbalubbadubdub), we logged into http://10.49.176.26/login.php and gained access to /portal.php, which exposes a web-based Command Panel allowing arbitrary Linux command execution as the www-data user.

<img width="1917" height="1017" alt="login" src="https://github.com/user-attachments/assets/8fd73892-9b6b-4313-a960-4bb92f418dae" />

### Retrieving the First Ingredient (Flag 1):

Running ls inside the Command Panel revealed Sup3rS3cretPickl3Ingred.txt in the current web directory (/var/www/html). Since the cat command is blocked by the application's filter, less was used to read the file:

### command
ls
less Sup3rS3cretPickl3Ingred.txt

<img width="1917" height="1015" alt="1st ingredient" src="https://github.com/user-attachments/assets/6c18094b-a8f5-492a-9ef7-d3abac5ebe75" />

### Retrieving the Second Ingredient (Flag 2):

Enumerating user home directories via ls /home/rick uncovered a file named second ingredients. Wrapping the filename in double quotes to handle the space allowed reading its contents:

### command

ls /home/rick
less "/home/rick/second ingredients"

<img width="1917" height="1008" alt="2nd ingredient" src="https://github.com/user-attachments/assets/116b5c45-8b51-48f2-b4d0-5207e46e32f1" />

## Privilege Escalation (Root Flag)

### Sudo Misconfiguration Discovery:

Checking the sudo privileges assigned to www-data revealed unrestricted root access without requiring a password ((ALL) NOPASSWD: ALL):

### command

sudo -l

<img width="1917" height="1013" alt="Screenshot 2026-12-06 171147" src="https://github.com/user-attachments/assets/d1077beb-a25b-4eba-a63b-fee20deff39b" />

### Retrieving the Third Ingredient (Flag 3 / Root):

Leveraging sudo to list and read files inside the /root directory revealed 3rd.txt:

### command

sudo ls /root
sudo less /root/3rd.txt

<img width="1917" height="1015" alt="3rd ingreedient" src="https://github.com/user-attachments/assets/31bb9bce-ad10-4a71-94df-39332a3ecde9" />

## 5. Conclusion

<img width="1917" height="1017" alt="Screenshot 2026-12-06 171743" src="https://github.com/user-attachments/assets/d370a5e4-8c6a-47f2-9c1a-5c293d9e0b2d" />


The **Pickle Rick** machine was successfully compromised, and all three secret ingredients (flags) were retrieved. Through systematic enumeration using `nmap` and `gobuster`, sensitive information left exposed in the HTML source code (`R1ckRul3s`) and `robots.txt` (`Wubbalubbadubdub`) provided unauthorized access to the administrative Command Panel. By bypassing basic command filtering (`cat` replaced with `less`) and exploiting an overly permissive `sudo` configuration (`(ALL) NOPASSWD: ALL`) assigned to the `www-data` user, full `root` privilege escalation was achieved.

### Key Security Takeaways & Remediation
* **Remove Sensitive Comments & Credentials:** Never leave usernames in client-side HTML comments or store plaintext passwords inside publicly accessible files like `robots.txt`.
* **Enforce Proper Input Validation:** Relying on simple command blacklists (blocking `cat`) is ineffective against OS command injection; avoid exposing direct system shells via web interfaces.
* **Apply the Principle of Least Privilege:** Restrict the `www-data` service account from executing unrestricted `sudo` commands without password authentication.
