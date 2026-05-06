# THM-Linux-Privilege-Escalation
A write up for TryHackMe linux privilege escalation lab

# Room information
- Platform: https://tryhackme.com/
- Room Name: https://tryhackme.com/room/linprivesc
- Difficulty: Medium
- Date Completed: 06/05/2026

# What is Privilege Escalation?
Privilege escalation is a cybersecurity attack technique where a threat actor increases their level of access on a target system. This usually involves moving from a low-privileged user account to a higher-privileged account such as root or administrator.

Privilege escalation is commonly used after an attacker gains initial access to a system through methods such as phishing, weak passwords, exposed services, or stolen credentials.

# How Privilege Escalation Works
Privilege escalation attacks typically begin when an attacker gains access to a low-level or guest account. These accounts are easier to compromise because they are more common and often have weaker security controls.

Although low-level accounts have limited permissions, attackers use them as a foothold to:
- Enumerate the system
- Identify vulnerabilities and misconfigurations
- Discover weak permissions or exposed credentials
- Exploit vulnerable services or binaries
- Gain root or administrator access

Once elevated privileges are obtained, attackers can:

- Access sensitive data
- Install backdoors
- Move laterally across systems
- Maintain persistence within the environment

  # Tools used
- LinPeas
https://github.com/carlospolop/PEASS-ng/tree/master/linPEAS
- LinEnum
https://github.com/rebootuser/LinEnum
- Linux Exploit Suggester (LES)
https://github.com/mzet-/linux-exploit-suggest
- Linux Smart Enumeration (LSE)
https://github.com/diego-treitos/linux-smart-enumeration
- Linux Priv Checker
https://github.com/linted/linuxprivchecker

# Step 1 — Enumeration
# What is Enumeration?
Enumeration is the process of gathering detailed information about a system after gaining initial access.

It is one of the most important phases of privilege escalation because it helps identify:
- Users and groups
- Running services
- System configurations
- Installed software
- Misconfigurations
- Vulnerabilities
- Weak permissions
- Sensitive files and credentials

Proper enumeration increases the chances of successfully escalating privileges while reducing unnecessary actions on the target system.

# Summary
After gaining initial access to the target machine, the following checks were performed:
 Check Hostname
<img width="229" height="23" alt="Hostname" src="https://github.com/user-attachments/assets/d3ba6b4d-e3d8-4f3b-9a39-e501cdcab54f" />

Check Kernel Version
<img width="406" height="28" alt="Linux kernel" src="https://github.com/user-attachments/assets/1f2d5250-2b47-4c45-abc3-7faeff77f182" />

Check Linux Distribution
<img width="194" height="25" alt="Linux type" src="https://github.com/user-attachments/assets/8a154c1b-2377-4f4d-ab7b-05cedd3c91c8" />

Check python Version
<img width="110" height="41" alt="Python version" src="https://github.com/user-attachments/assets/82352da0-e000-4927-b08c-67b2c0e8d861" />

# Step 2 — Automated Enumeration Tools
# Summary
To speed up the enumeration process, several automated tools were installed and executed.

These tools help identify:
- SUID binaries
- Writable directories
- Misconfigured cron jobs
- Weak file permissions
- Kernel exploits
- Capability abuses
- PATH vulnerabilities
<img width="1228" height="744" alt="Enumeration tools" src="https://github.com/user-attachments/assets/950df8e9-b93b-4e01-ab76-ac2ffaad998e" />

# Linux Privilege Escalation — Kernel Exploit
# Summary
Using the Linux kernel version identified during enumeration, a search was conducted on exploit databases to locate a vulnerability affecting the target kernel.

Steps Performed
- Identified the kernel version
- Searched for public exploits
- Modified the exploit code to match the target environment
- Transferred the exploit to the target machine
- Compiled and executed the exploit
  
Transfer Exploit to Target

Start Python HTTP Server on Attacker Machine
<img width="727" height="249" alt="Python_server" src="https://github.com/user-attachments/assets/aeb9d429-70b7-4c97-a387-2615a16a0978" />

Download Exploit on Target Machine
<img width="757" height="200" alt="WGET" src="https://github.com/user-attachments/assets/aa49e6f4-5e6b-46e3-8c49-30c9a7de8266" />

Compile Exploit and execute exploit
<img width="703" height="266" alt="GCC_RootPriviledge" src="https://github.com/user-attachments/assets/1fc90fd0-155a-4e4a-bcfd-0ef7e6d7d6e0" />

After successful exploitation, root privileges were obtained and hidden flags could be accessed.
<img width="1444" height="230" alt="Xploit_Flag" src="https://github.com/user-attachments/assets/28ba050f-2429-4581-afe1-c006041fe420" />

# Linux Privilege Escalation — Sudo
# Summary
The sudo command allows permitted users to execute commands with elevated privileges.
Misconfigured sudo permissions can lead to privilege escalation.

Check Sudo Privileges with sudo -l
This command lists all commands the current user can execute with sudo permissions.

GTFOBins Abuse
Using GTFOBins, dangerous binaries with sudo permissions can be abused to gain root access.
<img width="374" height="75" alt="Karen-Processes" src="https://github.com/user-attachments/assets/3e7ca69d-2844-4a2d-89a5-1e726e97be59" />

Access Sensitive Files
Read Shadow File: This allows access to password hashes stored on the system.
<img width="1222" height="61" alt="Frank hash" src="https://github.com/user-attachments/assets/98ca06ac-e437-44f1-bcb9-77c3012d5edf" />

After successful exploitation, root privileges were obtained and hidden flags could be accessed.
<img width="689" height="242" alt="Flag2" src="https://github.com/user-attachments/assets/3c09b5fc-8c8a-4f28-9a70-c53a73885d28" />




