# MITRE ATT&CK Mapping

All attacks simulated in this lab mapped to the MITRE ATT&CK framework.

---

## Attack Map

| Tactic | Technique | ID | Tool | Detection |
|---|---|---|---|---|
| Reconnaissance | Network Service Discovery | T1046 | Nmap | Firewall logs |
| Credential Access | Brute Force: Password Guessing | T1110.001 | Hydra | EventCode 4625 |
| Credential Access | Password Spraying | T1110.003 | CrackMapExec | EventCode 4625 multiple accounts |
| Discovery | Domain Account Discovery | T1087.002 | CrackMapExec | EventCode 4662 |
| Lateral Movement | Remote Services: RDP | T1021.001 | Hydra | EventCode 4625 |
| Lateral Movement | Remote Services: SMB | T1021.002 | CrackMapExec | EventCode 4625 |
| Defense Evasion | Valid Accounts | T1078 | CrackMapExec | EventCode 4624 |
| Persistence | Create Account | T1136 | Manual | EventCode 4720 |
| Privilege Escalation | Valid Accounts: Local Accounts | T1078.003 | Manual | EventCode 4672 |

---

## Technique Details

### T1046 — Network Service Discovery
- **Tool:** Nmap 7.99
- **Command:** `nmap -sS -A <target>`
- **Detection:** Network logs, IDS alerts

### T1110.001 — Brute Force: Password Guessing
- **Tool:** Hydra v9.6
- **Command:** `hydra -l administrator -P rockyou.txt rdp://<target>`
- **Detection:** EventCode 4625 high volume same account
- **SPL:** `index=* EventCode=4625 | stats count by Account_Name | where count > 5`

### T1110.003 — Password Spraying
- **Tool:** CrackMapExec
- **Command:** `crackmapexec smb <DC IP> -u users.txt -p passwords.txt`
- **Detection:** EventCode 4625 spread across multiple accounts from same IP
- **SPL:** `index=* host="DC01" EventCode=4625 | stats dc(Account_Name) as unique_accounts by Source_Network_Address | where unique_accounts > 3`

### T1087.002 — Domain Account Discovery
- **Tool:** CrackMapExec
- **Command:** `crackmapexec smb <DC IP> -u jsmith -p Password123! --users`
- **Detection:** EventCode 4662 on DC01
- **SPL:** `index=* host="DC01" EventCode=4662 | stats count by Account_Name`

### T1021.001 — Remote Services: RDP
- **Tool:** Hydra v9.6
- **Port:** 3389
- **Detection:** EventCode 4625 Logon Type 3

### T1078 — Valid Accounts
- **Tool:** CrackMapExec
- **Detection:** EventCode 4624 after spray attempts
- **SPL:** `index=* host="DC01" EventCode=4624 | stats count by Account_Name, Source_Network_Address`

---

## Coverage Summary

```
Tactics covered:
✅ Reconnaissance
✅ Credential Access
✅ Discovery
✅ Lateral Movement
✅ Defense Evasion
✅ Persistence
✅ Privilege Escalation
⬜ Execution (future — Sysmon)
⬜ Exfiltration (future)
⬜ Impact (future)
```
