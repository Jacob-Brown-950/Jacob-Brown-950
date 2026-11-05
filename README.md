# Jacob Brown

<a href="https://www.linkedin.com/in/jacob-brown-950jrb/"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://profile.hackthebox.com/profile/019cba23-98cd-71f3-9641-0442c2f4ff14"><img src="https://img.shields.io/badge/-Hack%20The%20Box-111927?&style=for-the-badge&logo=hackthebox&logoColor=9FEF00" /></a>
<a href="https://www.comptia.org/certifications/network"><img src="https://img.shields.io/badge/-Network%2B-FF0000?&style=for-the-badge&logo=CompTIA&logoColor=white" /></a>

I'm a systems and cybersecurity administrator at Hickory Computer, an MSP in Hickory, NC. Since May 2024 I've been the main security contact for 1,200+ endpoints and 100+ Microsoft 365 tenants across our clients. I'm finishing the Hack The Box CPTS path and working toward a career in offensive security.

## At work

- Contained 30+ incidents from breach to remediation, including a business email compromise with forged wire transfer signatures and a firewall compromise at an enterprise client.
- Found an undocumented remote code execution vulnerability on a client device during an authorized test. Disclosure with the vendor is in progress.
- Run weekly internal and external Greenbone scans and check each finding by hand before it gets patched.
- Rebuilt GDAP relationships for 103 tenants, replacing blanket Global Administrator access with 14 scoped roles. I host our CIPP instance on Azure App Service to manage those tenants.
- Moved 1,500 credentials out of a local CRM and into an enterprise password manager, organized by customer and scope.

## Offensive security training

I study about two hours a day after work. As of November 2026 I'm 92.9% through the CPTS path and currently working through Windows Privilege Escalation (61%). I plan to sit the exam in December 2026 or January 2027.

My Obsidian notes from the path are up to 249 pages covering 130+ tools: service enumeration by port, AD and Kerberos attacks, credential hunting, and pivoting.

## Projects

- [Evilginx phishing lab](https://github.com/Jacob-Brown-950/Evilginx-Phishing-Project): Evilginx2 on a VPS with my own domain and a Let's Encrypt certificate. I phished myself to see how session token theft gets past MFA, then tested Conditional Access and session controls against the same setup.
- [Malware analysis environment](https://github.com/Jacob-Brown-950/Malware-Analysis-Environment): an isolated VirtualBox lab with FLARE VM, REMnux and pfSense, so samples can run without touching anything real.
- [30 Day SOC Challenge](https://github.com/Jacob-Brown-950/30-Day-SOC-Project): MyDFIR's challenge. ELK on Vultr, Sysmon log ingestion, and Kibana alerts and dashboards for SSH and RDP brute force attempts.
- [Wazuh SOC lab](https://github.com/Jacob-Brown-950/Wazuh-SOC-Lab): Wazuh indexer, manager and dashboard installed piece by piece on a physical server in my home lab, with agents deployed and test alerts generated.
- [pfSense plus Blumira](https://github.com/Jacob-Brown-950/pfSense-plus-SIEM): a Blumira sensor and honeypot on Ubuntu, feeding dynamic blocklists into pfSense through pfBlockerNG.
- [Blue team CTFs](https://github.com/Jacob-Brown-950/Blue-Team-CTFs): my work on CyberDefenders and other blue team labs, including PsExec Hunt, Tomcat Takeover, WebStrike and Poisoned Credentials.
- [Cloud uploader CLI](https://github.com/Jacob-Brown-950/Capstone-Project-CloudUploader-CLI): a Bash script that uploads files to Azure Blob Storage through the Azure CLI.

## Tools

**Offensive:** Nmap, Metasploit, Burp Suite, BloodHound, Impacket, NetExec, Rubeus, Certipy, Mimikatz, Responder, Kerbrute, PowerView, Hashcat, John the Ripper, ffuf, Gobuster, sqlmap, Ligolo-ng, Evil-WinRM, Evilginx, Mythic, Hydra

**Defensive and infrastructure:** Entra ID, Microsoft 365, Conditional Access, CIPP, Active Directory, Group Policy, SentinelOne, Blackpoint, Wazuh, ELK, Greenbone, pfSense, SonicWall, Ubiquiti, Wireshark, CyberChef, NinjaOne, Acronis

BloodHound, Burp Suite, Impacket, Metasploit and NetExec are HTB Verified on my Hack The Box profile.
