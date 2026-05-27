# Sysmon Setup Guide

Sysmon (System Monitor) provides detailed Windows event logging far beyond default Windows logs.

---

## What is Sysmon?

Sysmon is a free Microsoft Sysinternals tool that logs:
- Every process created with full command line
- Every network connection with process name
- Every file created
- Every registry change
- DNS queries

---

## Download Sysmon

On Windows 10 VM or DC01:
```
https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon
```

---

## Download Sysmon Config

Use the popular SwiftOnSecurity config:
```
https://github.com/SwiftOnSecurity/sysmon-config/blob/master/sysmonconfig-export.xml
```

---

## Install Sysmon

Open CMD as Administrator:
```
sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

---

## Key Sysmon Event IDs

| Event ID | Description | SOC Use |
|---|---|---|
| 1 | Process creation | Detect malware, suspicious commands |
| 3 | Network connection | Detect C2, lateral movement |
| 7 | Image loaded | Detect DLL injection |
| 8 | Remote thread | Detect process injection |
| 11 | File created | Detect ransomware, droppers |
| 12 | Registry modified | Detect persistence |
| 22 | DNS query | Detect DNS exfiltration |

---

## Splunk Detection Queries with Sysmon

**Detect suspicious process creation:**
```
index=* source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 | table _time, host, Image, CommandLine, ParentImage
```

**Detect network connections:**
```
index=* source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3 | table _time, host, Image, DestinationIp, DestinationPort
```

**Detect DNS queries:**
```
index=* source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=22 | table _time, host, Image, QueryName
```
