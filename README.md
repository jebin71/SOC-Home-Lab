# 🔴 Home SOC Lab — Threat Detection & Incident Response

![SOC Lab](https://img.shields.io/badge/SIEM-Splunk-orange) ![Kali](https://img.shields.io/badge/Attacker-Kali%20Linux-blue) ![Windows](https://img.shields.io/badge/Target-Windows%2010-lightblue) ![AD](https://img.shields.io/badge/AD-Windows%20Server%202022-purple) ![Status](https://img.shields.io/badge/Status-Complete-green)

## Overview
Built a home Security Operations Center (SOC) lab to simulate real world cyberattacks and detect them using Splunk SIEM. This project demonstrates core SOC analyst skills including log analysis, threat detection, alert creation, dashboard building, Active Directory attack simulation, and incident response documentation.

---

## Lab Architecture

```
Phone Hotspot (10.230.255.x)
        |
        |--- Laptop 1 (Splunk SIEM)
        |        └── Splunk Enterprise 10.2.3
        |
        |--- Laptop 2 (VMware Workstation)
                 ├── Kali Linux (Attacker) 10.230.255.244
                 ├── Windows 10 Pro (Workstation) 10.230.255.50
                 │        └── Splunk Universal Forwarder
                 └── Windows Server 2022 (DC01) 10.230.255.100
                          ├── Active Directory (jebin.local)
                          └── Splunk Universal Forwarder
```

---

## Tools Used

| Tool | Purpose |
|---|---|
| Splunk Enterprise 10.2.3 | SIEM — log collection, detection, alerting, dashboards |
| Splunk Universal Forwarder | Log forwarding from Windows machines to Splunk |
| Kali Linux | Attacker machine |
| Windows 10 Pro VM | Target workstation |
| Windows Server 2022 | Domain Controller — Active Directory |
| VMware Workstation | Virtualization platform |
| Hydra v9.6 | RDP brute force tool |
| CrackMapExec | AD enumeration and password spray tool |
| Nmap 7.99 | Network reconnaissance and port scanning |

---

## Attacks Simulated

### Attack 1 — Network Reconnaissance (Nmap)
- Performed SYN scan against Windows 10 VM
- Identified open ports and running services
- OS fingerprinting detected Windows 10/11
- MITRE: T1046

### Attack 2 — RDP Brute Force (Hydra)
- Targeted administrator and jeb accounts on Windows 10
- Used rockyou.txt wordlist (14,344,399 passwords)
- Generated mass EventCode 4625 failed login events
- Detected by Splunk alert within 1 minute
- MITRE: T1110.001

### Attack 3 — AD Enumeration (CrackMapExec)
- Enumerated all domain users from jebin.local
- Identified Domain Admins group members
- Generated EventCode 4662 and 4624 on DC01
- MITRE: T1087.002

### Attack 4 — Password Spray (CrackMapExec)
- Sprayed common corporate passwords against all domain accounts
- Targeted jsmith, sjones, itadmin, administrator
- Avoided account lockout by using one password per account
- Detected by Splunk critical alert
- MITRE: T1110.003

---

## Detections Built in Splunk

### Brute Force Detection
```
index=* EventCode=4625 | stats count by Account_Name | where count > 5
```

### Password Spray Detection
```
index=* host="DC01" EventCode=4625 | stats dc(Account_Name) as unique_accounts by Source_Network_Address | where unique_accounts > 3
```

### AD Enumeration Detection
```
index=* host="DC01" EventCode=4662 | stats count by Account_Name | sort -count
```

### Successful Login After Attack
```
index=* host="DC01" EventCode=4624 | stats count by Account_Name, Source_Network_Address | sort -_time
```

### New Domain User Created
```
index=* host="DC01" EventCode=4720 | table _time, Account_Name, host
```

---

## Alerts Created

| Alert Name | Severity | Trigger | Schedule |
|---|---|---|---|
| Brute Force Detected | 🔴 High | More than 5 failed logins same account | Every 5 minutes |
| Password Spray Detected | 🔴 Critical | Same IP failing on 3+ accounts | Every 5 minutes |
| New User Account Created | 🔴 Critical | EventCode 4720 detected | Every 5 minutes |
| Privilege Escalation Detected | 🔴 Critical | EventCode 4672 detected | Every 5 minutes |
| Suspicious Process Execution | 🟡 Medium | EventCode 4688 detected | Every 10 minutes |

---

## SOC Dashboard Panels

1. **Brute Force Attempts by Account** — Bar chart showing targeted accounts
2. **Attack Timeline** — Line chart showing attack spikes over time
3. **Top Attacking IPs** — Table showing attacker source IPs
4. **Security Events Overview** — All EventCodes across the lab

---

## MITRE ATT&CK Mapping

| Tactic | Technique | ID | Tool |
|---|---|---|---|
| Reconnaissance | Network Service Discovery | T1046 | Nmap |
| Credential Access | Brute Force: Password Guessing | T1110.001 | Hydra |
| Credential Access | Password Spraying | T1110.003 | CrackMapExec |
| Discovery | Domain Account Discovery | T1087.002 | CrackMapExec |
| Lateral Movement | Remote Services: RDP | T1021.001 | Hydra |
| Defense Evasion | Valid Accounts | T1078 | CrackMapExec |

---

## Windows Event Codes Monitored

| EventCode | Description | Detection Use |
|---|---|---|
| 4625 | Failed login | Brute force and spray detection |
| 4624 | Successful login | Verify no breach after attack |
| 4720 | New user created | Persistence detection |
| 4672 | Admin rights assigned | Privilege escalation |
| 4688 | New process created | Malware detection |
| 4662 | AD object accessed | Enumeration detection |
| 4768 | Kerberos ticket requested | Kerberoasting detection |
| 4776 | DC auth attempt | Domain brute force |

---

## Active Directory Setup

| Component | Value |
|---|---|
| Domain Name | jebin.local |
| Domain Controller | DC01 (10.230.255.100) |
| Domain Users | jsmith, sjones, itadmin, administrator |
| Domain Admin | itadmin |
| Joined Workstation | DESKTOP-L7U8M68 |

---

## Incident Reports

- [IR-2026-001 — RDP Brute Force Attack](incident-reports/IR-2026-001.md)
- [IR-2026-002 — AD Password Spray Attack](incident-reports/IR-2026-002.md)

---

## Skills Demonstrated

| Skill | Evidence |
|---|---|
| SIEM Configuration | Splunk Enterprise setup and tuning |
| Log Analysis | Windows Event Log parsing and correlation |
| Threat Detection | Custom SPL detection queries |
| Alert Management | Automated Critical and High severity alerts |
| Incident Response | Full IR reports with IOCs and recommendations |
| Active Directory | Domain setup, user management, attack simulation |
| Attacker Mindset | Kali Linux, Hydra, CrackMapExec |
| MITRE ATT&CK | 6 technique mappings across 4 attacks |
| Network Security | Multi machine enterprise lab setup |

---

## Repository Structure

```
SOC-Home-Lab/
├── README.md
├── screenshots/
├── splunk-queries/
│   ├── detection-queries.md
│   └── dashboard-queries.md
├── incident-reports/
│   ├── IR-2026-001.md
│   └── IR-2026-002.md
├── mitre-attack/
│   └── mapping.md
├── setup-guide/
│   └── lab-setup.md
└── sysmon/
    └── sysmon-setup.md
```

---

## Analyst
**Name:** Jebin
**Date:** May 2026
**Focus:** SOC Analysis, Threat Detection, Incident Response, Active Directory Security
