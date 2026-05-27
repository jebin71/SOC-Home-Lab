# Splunk Detection Queries

All SPL queries used in this SOC lab for threat detection.

---

## Brute Force Detection

**Detect accounts with more than 5 failed logins:**
```
index=* EventCode=4625 | stats count by Account_Name | where count > 5
```

**Detailed failed login view:**
```
index=* EventCode=4625 | table _time, host, Account_Name, Source_Network_Address, Failure_Reason | sort -_time
```

**Failed logins by source IP:**
```
index=* EventCode=4625 | stats count by Source_Network_Address | sort -count
```

---

## Password Spray Detection

**Key detection — same IP targeting multiple accounts:**
```
index=* host="DC01" EventCode=4625 | stats dc(Account_Name) as unique_accounts by Source_Network_Address | where unique_accounts > 3
```

**Full spray detail view:**
```
index=* host="DC01" EventCode=4625 | stats count by Source_Network_Address, Account_Name | sort Source_Network_Address
```

**Timeline of spray attempts:**
```
index=* host="DC01" EventCode=4625 | timechart count by Account_Name span=5m
```

---

## Active Directory Detection

**AD enumeration detection:**
```
index=* host="DC01" EventCode=4662 | stats count by Account_Name | sort -count
```

**New domain user created:**
```
index=* host="DC01" EventCode=4720 | table _time, Account_Name, host
```

**User added to Domain Admins:**
```
index=* host="DC01" EventCode=4728 | table _time, Account_Name, Group_Name
```

**Kerberos ticket requests:**
```
index=* host="DC01" EventCode=4768 | stats count by Account_Name | sort -count
```

**Domain controller auth attempts:**
```
index=* host="DC01" EventCode=4776 | stats count by Account_Name | sort -count
```

---

## Login Analysis

**Successful logins:**
```
index=* EventCode=4624 | stats count by Account_Name, host | sort -_time
```

**Check if attack succeeded:**
```
index=* host="DC01" EventCode=4624 | stats count by Account_Name, Source_Network_Address | sort -_time
```

**Failed vs successful comparison:**
```
index=* (EventCode=4624 OR EventCode=4625) | stats count by EventCode
```

---

## Privilege Monitoring

**Admin rights assigned:**
```
index=* EventCode=4672 | stats count by Account_Name, host | where Account_Name!="SYSTEM"
```

**New process created:**
```
index=* EventCode=4688 | table _time, host, New_Process_Name, Creator_Process_Name
```

**Scheduled task created:**
```
index=* EventCode=4698 | table _time, host, Account_Name, Task_Name
```

---

## General Investigation

**All events from DC01:**
```
index=* host="DC01" | stats count by EventCode | sort -count
```

**All hosts overview:**
```
index=* | stats count by host | sort -count
```

**Events from attacker IP:**
```
index=* Source_Network_Address="10.230.255.244" | table _time, host, EventCode, Account_Name
```
