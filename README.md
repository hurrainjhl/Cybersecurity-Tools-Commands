#  Cybersecurity Tools & Commands — Reference Guide

> A structured, professional reference guide covering essential cybersecurity tools, commands, and switches used in ethical hacking and penetration testing.

---

## ⚠️ Ethical Disclosure

> **Content & Research:** All tool data, commands, switches, and categorization in this guide were compiled and written by the repository author based on personal study and hands-on learning.
>
> **README Formatting:** The README version of this guide was formatted and designed with the assistance of **Claude AI by Anthropic** — used strictly as a layout and formatting tool. No AI-generated security content is included.
>
> This repository is intended **solely for educational purposes and authorized security testing.**

---

##  Table of Contents

- [About](#about)
- [Categories Covered](#categories-covered)
- [Tools Reference](#tools-reference)
- [How to Use](#how-to-use)
- [Disclaimer](#disclaimer)

---

## About

This guide is a quick-reference cheat sheet for cybersecurity professionals, students, and CTF participants. It covers **8 major categories** of security tools with their core concepts, common commands, and key switches — all formatted for fast lookup during authorized assessments or study sessions.

---

## Categories Covered

| # | Category | Example Tools |
|---|----------|---------------|
| 01 | Reconnaissance & OSINT | Whatweb, Netcraft, Maltego, Shodan, theHarvester |
| 02 | Network Scanning & Host Discovery | Nmap, Masscan, Hping, Angry IP Scanner |
| 03 | Enumeration & Service Discovery | nbtscan, Wireshark, SNMPwalk, Dig, Fierce |
| 04 | Vulnerability Scanning | Nessus, Nikto, OpenVAS, Qualys WAS |
| 05 | Web Application Testing | Burp Suite, OWASP ZAP, SQLMap, WPScan, DirBuster |
| 06 | Social Engineering & Phishing | SET, ShellPhish, Gophish, LUCY |
| 07 | Exploitation & Post-Exploitation | Metasploit, Ettercap, macof |
| 08 | Evasion, Tunneling & Firewall Bypass | Nmap -f/-D, HTTunnel, Loki, Fpipe |

---

## Tools Reference

### 01 — Reconnaissance & OSINT

| Tool | What It Does | Key Switches / Commands |
|------|-------------|------------------------|
| **Whatweb** | Identifies technology stack behind a website (CMS, server, plugins). | `--aggression 1–4` (1=Passive · 4=Aggressive) |
| **Netcraft** | Passive — shows hosting history, OS changes, SSL certificate info. | Web-based, no CLI |
| **Shodan** | Search engine for internet-connected devices (servers, cams, routers). | Web-based search queries |
| **Maltego** | Graphical OSINT — maps relationships between people, domains, IPs. | GUI-based |
| **FOCA** | Extracts hidden metadata from PDFs/Word docs (authors, paths, software). | GUI-based |
| **theHarvester** | Collects emails and subdomains from Google, Bing, LinkedIn. | `theHarvester -d example.com -b google` |
| **Urlcrazy** | Finds typosquatting domains (e.g. `microsoft.cm` vs `.com`). | No specific switch |
| **Google Dorks** | Advanced search operators to find exposed sensitive files/data. | `site:` `filetype:` `intitle:` `inurl:` |
| **Whois** | Queries domain registration details (owner, registrar, expiry). | `whois example.com` |

---

### 02 — Network Scanning & Host Discovery

| Tool | What It Does | Key Switches / Commands |
|------|-------------|------------------------|
| **Nmap** | Swiss Army knife of networking — scans live hosts, open ports, OS, services. | `-sT` `-sS` `-sU` `-O` `-sV` `-p` `-f` `-D` `--source-port` `--mtu` `-iL` |
| **Masscan / Zmap** | Ultra-fast scanners for scanning large IP ranges across the internet. | Similar syntax to Nmap, speed-optimized |
| **Hping** | Crafts custom TCP/IP packets to test firewall rules and responses. | `-S` (SYN) `-A` (ACK) `-p <port>` |
| **Angry IP Scanner** | Lightweight GUI scanner — pings IP ranges and shows open ports. | GUI — set IP range and scan |
| **SoftPerfect Net Scanner** | Scans IP ranges; shows open ports, NetBIOS shares, MAC addresses. | GUI — auto-detects local IP range |
| **SolarWinds IP Browser** | Uses SNMP to discover routers/switches and their configurations. | GUI — requires SNMP community string |

---

### 03 — Enumeration & Service Discovery

| Tool | What It Does | Key Switches / Commands |
|------|-------------|------------------------|
| **Nmap NSE Scripts** | Extend Nmap — extract HTTP headers, SMB shares, brute-force services. | `--script http-enum` `--script smb-enum-shares` |
| **nbtscan / nbtstat** | Enumerates NetBIOS name tables on Windows (computer names, usernames, MAC). | `nbtstat -A <IP>` |
| **Wireshark** | Network protocol analyzer — captures and inspects live traffic (passive). | GUI — select interface and capture |
| **Tcpdump** | Command-line packet sniffer (terminal equivalent of Wireshark). | `-i <interface>` `-c <count>` `-s <snap length>` |
| **SNMPwalk / snmpget** | Queries SNMP devices to retrieve full system information. | `snmpwalk -v2c -c public <IP>` |
| **Fierce / DNSrecon** | DNS recon — attempts zone transfers; brute-forces subdomains if blocked. | Tries AXFR zone transfer first |
| **Dig / Nslookup** | Queries DNS records (A, MX, NS, TXT, PTR). | `dig example.com MX` \| `nslookup 8.8.8.8` |

---

### 04 — Vulnerability Scanning

| Tool | What It Does | Key Switches / Commands |
|------|-------------|------------------------|
| **Nessus** | Comprehensive scanner — checks thousands of known CVEs and misconfigs. | GUI — configure target IPs and start scan |
| **Nikto** | Open-source web server scanner — checks outdated software, dangerous files. | `nikto -h <target>` |
| **OpenVAS** | Open-source alternative to Nessus for vulnerability scanning. | GUI-based, similar to Nessus |
| **Qualys WAS** | Cloud-based web application scanner for SQLi, XSS, and misconfigurations. | Web-based, no CLI |

---

### 05 — Web Application Testing

| Tool | What It Does | Key Switches / Commands |
|------|-------------|------------------------|
| **Burp Suite** | Intercepting proxy — view/modify HTTP requests/responses in real time. | Set browser proxy to `127.0.0.1:8080` · Intruder for brute-force/fuzzing |
| **OWASP ZAP** | Free alternative to Burp Suite — intercepts and scans web apps. | GUI — set proxy and start spidering |
| **DirBuster** | Brute-forces hidden directories and files on a web server using wordlists. | GUI — set target URL and select wordlist |
| **CeWL** | Generates custom wordlists by crawling a target website. | `cewl -w list.txt <target>` |
| **SQLMap** | Automates detection and exploitation of SQL Injection vulnerabilities. | `--url` `--dbs` `--tables` `--dump` `--os-shell` |
| **WPScan** | WordPress scanner — enumerates users, themes, plugins, vulnerabilities. | `--enumerate u` `--enumerate t` `--enumerate p` |
| **WebInspect** | Commercial web app scanner for deep analysis of complex applications. | GUI-based |

---

### 06 — Social Engineering & Phishing

| Tool | What It Does | Key Switches / Commands |
|------|-------------|------------------------|
| **SET** | Framework for phishing emails, fake websites, and malicious payloads. | Menu: Option 1=Spear Phishing · Option 2=Website Attack Vectors |
| **ShellPhish** | Creates fake login pages for social media platforms to capture credentials. | Command-line phishing server |
| **Gophish / Phishing Frenzy** | Open-source phishing campaign frameworks — templates, click tracking. | Web-based GUI |
| **LUCY** | Commercial social engineering platform with phishing and training modules. | Web-based GUI |

---

### 07 — Exploitation & Post-Exploitation

| Tool | What It Does | Key Switches / Commands |
|------|-------------|------------------------|
| **Metasploit** | Framework for developing and executing exploits against target machines. | `use <module>` `set RHOSTS <IP>` `run` / `exploit` `db_nmap` |
| **Ettercap** | Man-in-the-Middle (MITM) — ARP spoofing, sniffing, session hijacking. | CLI/GUI — poisons ARP cache |
| **macof** | Floods switch with random MACs to cause CAM table overflow. | Command-line, no specific switch |

---

### 08 — Evasion, Tunneling & Firewall Bypass

| Tool | What It Does | Key Switches / Commands |
|------|-------------|------------------------|
| **Nmap (Evasion)** | Bypass firewalls using fragmentation, decoys, MTU manipulation. | `-f` `-D` `--source-port <port>` `--mtu <size>` |
| **Loki (ICMP Tunneling)** | Embeds a backdoor shell inside ICMP Echo (ping) packets. | Command-line tool |
| **AckCmd (ACK Tunneling)** | Tunnels commands inside TCP ACK packets to bypass stateless firewalls. | Command-line tool |
| **HTTunnel / Super Net Tunnel** | Tunnels any traffic (RDP, SSH) inside HTTP/HTTPS packets. | GUI/CLI — sets up a tunnel server |
| **Fpipe / Datapipe** | Port redirectors — forward traffic from allowed port to blocked port. | `fpipe -l 80 -r 139 <target>` |

---

## How to Use

1. **Students** — Use this as a study reference for CEH, OSCP, CompTIA Security+, or any ethical hacking certification.
2. **Pentesters** — Quick-lookup during authorized engagements for command syntax and tool selection.
3. **CTF Players** — Reference for choosing the right tool per challenge category.
4. **README Version** — Download the formatted README from this repository for offline use or LinkedIn sharing.

---

## Disclaimer

> **This repository is strictly for educational purposes and authorized security testing.**
>
> Unauthorized use of any tool listed here against systems you do not own or have **explicit written permission** to test is **illegal** under the Computer Fraud and Abuse Act (CFAA), the UK Computer Misuse Act, and equivalent laws in other jurisdictions.
>
> The author takes **no responsibility** for any misuse of the information provided in this repository. Always obtain proper written authorization before conducting any security assessment.
>
> **Always hack ethically. Always hack legally.**

---

## 📎 Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Kali Linux Tools](https://www.kali.org/tools/)
- [Exploit-DB](https://www.exploit-db.com/)
- [HackTheBox](https://www.hackthebox.com/)
- [TryHackMe](https://tryhackme.com/)

---

*README designed with formatting assistance from Claude AI (Anthropic). All security content researched and compiled by the repository author.*
