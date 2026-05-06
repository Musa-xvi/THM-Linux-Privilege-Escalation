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

# Linux Privilege Escalation — SUID
# Summary
SUID (Set User ID) binaries execute with the permissions of the file owner rather than the current user.
Misconfigured SUID binaries can be abused to gain elevated privileges.

Find SUID Binaries
<img width="684" height="86" alt="find command" src="https://github.com/user-attachments/assets/923bbc34-2897-4131-9f5f-e5f1c8d840aa" />

Extract Password Hashes

If direct access to /etc/shadow is restricted, alternative methods such as base64 can be used to encode sensitive data.
<img width="689" height="84" alt="base64" src="https://github.com/user-attachments/assets/bfc5b9ef-bc17-480b-8f1f-5aa830d93160" />

<img width="1536" height="223" alt="User2 Hash" src="https://github.com/user-attachments/assets/2be5f069-b8fd-478d-b26a-b902b82e9991" />

Crack Password Hashes

Hashes can be cracked using:
- John the Ripper
- Hashcat
- Online hash databases

 <img width="1237" height="108" alt="user2 password" src="https://github.com/user-attachments/assets/a5b3cbb1-7d45-4f8d-a821-5bf3ec37b931" />

# Linux Privilege Escalation — Capabilities

# Summary
Linux capabilities provide fine-grained privilege control for processes and binaries.
Improperly configured capabilities can allow privilege escalation without requiring full root permissions.

Check Enabled Capabilities
<img width="495" height="81" alt="Grep Command" src="https://github.com/user-attachments/assets/782cb805-67af-4aca-86e2-096ca1383836" />

Exploit Vim Capability
This command spawns a root shell using Python inside Vim.

./vim -c ':py3 import os; os.setuid(0); os.execl("/bin/sh","sh","-c","reset; exec sh")'

# Linux Privilege Escalation — Cron Jobs
What are Cron Jobs?

Cron jobs are scheduled tasks that execute automatically at specific times.
If scripts executed by cron jobs are writable by low-privileged users, they can be modified to execute malicious commands.

Enumerate Cron jobs
cat /etc/crontab
<img width="400" height="197" alt="Crontab" src="https://github.com/user-attachments/assets/25790b9d-b1cc-4826-98ac-1b192b4843c9" />

Exploit Writable Script
A writable script such as backup.sh can be modified to execute a root shell.

<img width="365" height="218" alt="backup_sh" src="https://github.com/user-attachments/assets/c5e79c85-424f-412e-be53-22ce7e25fec3" />

Change File Permissions

chmod +x backup.sh

Once executed by cron, the script grants elevated privileges.
We can get Matt's hash and decrypt the password

<img width="665" height="217" alt="Matt Hash" src="https://github.com/user-attachments/assets/f1425ffc-fd42-4fb0-a1ae-01ac6d4a0b68" />
<img width="1694" height="152" alt="Matts_Password" src="https://github.com/user-attachments/assets/bd82076b-b706-480e-b686-01032df82cab" />

# Linux Privilege Escalation — PATH Hijacking
# What is PATH?

PATH is an environment variable that tells Linux where to search for executable files.

If writable directories appear early in the PATH variable, attackers may hijack commands by placing malicious executables in those directories.

Find Writable Directories with command:

find / -writable 2>/dev/null | cut -d "/" -f 2,3 | sort -u
<img width="352" height="417" alt="Write_Path" src="https://github.com/user-attachments/assets/0b947c72-cc6e-4246-8f07-dee03a78b91e" />

Create Malicious Binary 
<img width="369" height="105" alt="TMP_folder" src="https://github.com/user-attachments/assets/734496f4-3f9f-4f7a-9bdf-fdbda61a817e" />

Execute Vulnerable Program
This results in privilege escalation if the vulnerable application executes commands without absolute paths.

<img width="722" height="192" alt="Root_Privilege" src="https://github.com/user-attachments/assets/fd91e18a-8474-4940-81f7-36ae0258c26b" />

We can get read a flag with root privilege

<img width="632" height="88" alt="Flag" src="https://github.com/user-attachments/assets/81e0c6c8-5ed6-4bba-b98d-4f039cc82f0d" />

# Linux Privilege Escalation — NFS
# Summary
NFS (Network File System) shares configured with no_root_squash allow remote root users to maintain root privileges on mounted shares.
This misconfiguration can lead to full root compromise.

Check Exported Shares
<img width="847" height="298" alt="Mountable_Drives" src="https://github.com/user-attachments/assets/57c39f70-4d51-4135-a08b-9244340c4cb0" />

Mount Vulnerable Share

mount -o rw TARGET-IP:/tmp /mnt

Create Malicious Binary

<img width="388" height="238" alt="nano" src="https://github.com/user-attachments/assets/0847b28d-9615-408c-b137-e8b132cf47fa" />

Compile Binary

<img width="500" height="88" alt="NFCC" src="https://github.com/user-attachments/assets/964a6177-19e5-4ab2-9a1d-4bc85d81258f" />

Set SUID Permission
chmod +s nfs

Execute Binary

This provides a root shell on the target machine.
<img width="540" height="72" alt="root access" src="https://github.com/user-attachments/assets/a103e8e0-0f00-45fc-abf9-584c7a9fd482" />

With root privilege access we can read the flag

<img width="422" height="150" alt="Flag" src="https://github.com/user-attachments/assets/a0b2d43d-ae1a-4cfe-9f6c-98eda09be058" />

# Conclusion
Linux privilege escalation relies heavily on proper enumeration and identifying system misconfigurations. Common privilege escalation vectors include:
- Kernel vulnerabilities
- Misconfigured sudo permissions
- SUID binaries
- Linux capabilities
- Writable cron jobs
- PATH hijacking
- NFS misconfigurations
  
Proper hardening, patch management, and least-privilege access controls are critical in preventing privilege escalation attacks.

# References 
- https://www.ibm.com/think/topics/privilege-escalation
- https://gtfobins.github.io
- https://book.hacktricks.xyz/linux-hardening/privilege-escalation
- https://github.com/carlospolop/PEASS-ng
- https://github.com/rebootuser/LinEnum
- https://github.com/mzet-/linux-exploit-suggester
- https://github.com/diego-treitos/linux-smart-enumeration



