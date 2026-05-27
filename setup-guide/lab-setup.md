# SOC Home Lab Setup Guide

Complete step by step guide to reproduce this lab environment.

---

## Requirements

| Component | Specification |
|---|---|
| Laptop 1 (Splunk) | i7, 16GB RAM, Windows |
| Laptop 2 (VMs) | i7, 16GB RAM, Windows |
| Network | Phone hotspot connecting both laptops |
| Virtualization | VMware Workstation |

---

## Part 1 — Splunk Setup (Laptop 1)

### Step 1 — Download Splunk Enterprise
- Go to splunk.com and create free account
- Download Splunk Enterprise for Windows
- Free license gives 500MB per day

### Step 2 — Install Splunk
- Run installer as Administrator
- Select Local System account
- Set admin username and password
- Access at http://localhost:8000

### Step 3 — Enable Log Receiving
1. Settings → Forwarding and Receiving
2. Configure Receiving → New Receiving Port
3. Enter port 9997
4. Save

### Step 4 — Add Windows Event Logs
1. Settings → Data Inputs → Local Event Log Collection
2. Select Security, System, Application logs
3. Save

### Step 5 — Open Firewall Port
```
netsh advfirewall firewall add rule name="Splunk9997" dir=in action=allow protocol=TCP localport=9997
```

---

## Part 2 — VMware Setup (Laptop 2)

### Step 1 — Install VMware Workstation
- Download VMware Workstation Player (free)
- Install on Laptop 2

### Step 2 — Set Up Kali Linux VM
- Download Kali Linux ISO from kali.org
- Create new VM in VMware
- Set network adapter to Bridged mode
- Install Kali Linux

### Step 3 — Set Up Windows 10 Pro VM
- Download Windows 10 ISO from Microsoft
- Create new VM in VMware
- Set network adapter to Bridged mode
- Install Windows 10 Pro

---

## Part 3 — Universal Forwarder Setup (Windows 10 VM)

### Step 1 — Enable RDP
```
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f
```
```
netsh advfirewall firewall set rule group="remote desktop" new enable=Yes
```

### Step 2 — Enable Audit Policy
```
auditpol /set /subcategory:"Logon" /failure:enable
auditpol /set /subcategory:"Logon" /success:enable
gpupdate /force
```

### Step 3 — Install Universal Forwarder
- Download from splunk.com/universalforwarder
- Install with these settings:
  - Select Security, System, Application logs
  - Deployment Server: leave blank
  - Receiving Indexer: [Laptop 1 IP]:9997

### Step 4 — Verify Connection
On Splunk search:
```
index=* | stats count by host
```
Should show both machines.

---

## Part 4 — Running Attacks (Kali Linux)

### Extract rockyou.txt
```
gunzip /usr/share/wordlists/rockyou.txt.gz
```

### Nmap Port Scan
```
nmap -sS -A [Windows 10 VM IP]
```

### Hydra RDP Brute Force
```
hydra -l administrator -P /usr/share/wordlists/rockyou.txt rdp://[Windows 10 VM IP] -t 1 -V -W 3
```

---

## Part 5 — Splunk Alerts Setup

### Brute Force Alert
1. Search and Reporting → Run search:
```
index=* EventCode=4625 | stats count by Account_Name | where count > 5
```
2. Save As Alert
3. Title: Brute Force Detected
4. Schedule: Cron `*/5 * * * *`
5. Severity: High
6. Action: Add to Triggered Alerts

---

## Part 6 — Dashboard Setup

1. Dashboards → Create New Dashboard
2. Select Dashboard Studio
3. Add panels with these searches:
   - Brute Force by Account
   - Attack Timeline
   - Attacker IPs
   - Security Events Overview
4. Save dashboard
