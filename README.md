# 📋 CEH Exam Cheat Sheet

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Exam%20Ready-brightgreen.svg)](#)
[![Pages](https://img.shields.io/badge/Cheat%20Sheets-20%2B-blue.svg)](#)

**Ultimate quick reference guide for CEH exam preparation**

⚡ [Quick Links](#quick-links) • 🔍 [Domain List](#domain-list) • 📚 [Key Concepts](#key-concepts) • 🎯 [Exam Tips](#exam-tips)

</div>

---

## 📌 Quick Links

| # | Domain | Topics |
|:---:|--------|--------|
| **1** | Reconnaissance | OSINT, Footprinting, Scanning |
| **2** | Scanning & Enumeration | Port Scanning, Service Enumeration |
| **3** | Gaining Access | Password Cracking, Exploits |
| **4** | Maintaining Access | Trojans, Backdoors, Rootkits |
| **5** | Covering Tracks | Log Deletion, Data Hiding |
| **6** | Cryptography | Encryption, Hashing, PKI |
| **7** | Network Security | Firewalls, IDS, VPN, Wireless |
| **8** | Web Application | OWASP Top 10, SQL Injection, XSS |

---

## 🎯 Essential Commands Quick Ref

### Network & Scanning
```bash
# DNS Enumeration
dig domain.com
nslookup domain.com
host domain.com

# Port Scanning
nmap -sV target.com
nmap -O target.com
netstat -ano

# Packet Capture
tcpdump -i eth0 -w capture.pcap
```

### System Enumeration
```bash
# Linux System Info
uname -a
whoami
id

# Windows System Info
systeminfo
wmic os get osversion
net user
```

---

## 🔒 Cryptography Key Points

- **DES**: 56-bit key, 8-byte blocks (Broken)
- **3DES**: 168-bit key, 8-byte blocks
- **AES**: 128/192/256-bit keys (Secure)
- **MD5**: 128-bit hash (Deprecated, collision vulnerability)
- **SHA-1**: 160-bit hash (Weak)
- **SHA-256**: 256-bit hash (Recommended)

### Common Hash Lengths
```
MD5:     32 hex chars (128 bits)
SHA-1:   40 hex chars (160 bits)
SHA-256: 64 hex chars (256 bits)
```

---

## 🌐 OWASP Top 10 Vulnerabilities

1. **Injection** - SQL, LDAP, Command Injection
2. **Broken Authentication** - Session Fixation, Weak Passwords
3. **Sensitive Data Exposure** - Unencrypted Data, Poor TLS
4. **XML External Entities (XXE)** - External Entity Attacks
5. **Broken Access Control** - Unauthorized Access
6. **Security Misconfiguration** - Default Credentials, Unnecessary Services
7. **Cross-Site Scripting (XSS)** - Reflected, Stored, DOM
8. **Insecure Deserialization** - Malicious Object Serialization
9. **Using Components with Known Vulnerabilities** - Outdated Libraries
10. **Insufficient Logging & Monitoring** - Poor Audit Trails

---

## 🔐 Firewall Basics

### Types
- **Stateless**: Packet-by-packet filtering
- **Stateful**: Connection tracking
- **Application Level**: Deep packet inspection

### Default Ports to Know
```
HTTP:    80
HTTPS:   443
SSH:     22
FTP:     21
Telnet:  23
SMTP:    25
DNS:     53
DHCP:    67, 68
RDP:     3389
```

---

## 🎓 Exam Tips & Tricks

✅ **DO:**
- Read questions carefully
- Mark difficult questions and return
- Manage time: 4 hours, 125 questions
- Review flagged questions
- Know command syntax

❌ **DON'T:**
- Panic on hard questions
- Spend too long on one question
- Guess randomly
- Leave questions unanswered
- Forget about exam scope

---

## 📊 Password Cracking Techniques

- **Dictionary Attack**: Common password list
- **Brute Force**: All character combinations
- **Rainbow Table**: Pre-computed hashes
- **Hybrid**: Dictionary + Special characters
- **Mask Attack**: Pattern-based

### Common Tools
- John the Ripper
- Hashcat
- Hydra
- L0phtCrack

---

## 🛡️ Key Defense Mechanisms

| Security Control | Purpose |
|------------------|----------|
| **WAF** | Web Application Firewall |
| **IDS/IPS** | Intrusion Detection/Prevention |
| **SIEM** | Security Information & Event Management |
| **EDR** | Endpoint Detection & Response |
| **DLP** | Data Loss Prevention |

---

## 📚 How to Use This Cheat Sheet

1. **Before Exam**: Quick review of all domains
2. **During Study**: Reference for key concepts
3. **Last Minute**: Final review of commands
4. **Practice Tests**: Verify weak areas

---

## 💡 Additional Resources

- [CEH Official Curriculum](https://www.eccouncil.org/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CyberDefenders Labs](https://cyberdefenders.org/)

---

## 📝 Notes

- This is a quick reference, not a comprehensive study guide
- Use with your official CEH study materials
- Regularly update as exam content changes
- Practice labs are essential for success

---

<div align="center">

### ⭐ Found this helpful? Star it!

**Good Luck on Your CEH Exam! 🎯**

</div>

---

**License**: MIT  
**Last Updated**: December 2025  
**Author**: [Rohith D](https://github.com/ROHITHD300900)
