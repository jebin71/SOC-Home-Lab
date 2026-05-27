# Dashboard Queries

All SPL queries used in the SOC Monitoring Dashboard.

---

## Panel 1 — Brute Force Attempts by Account
```
index=* EventCode=4625 | stats count by Account_Name | sort -count
```
**Visualization:** Bar Chart
**Purpose:** Shows which accounts are being targeted most

---

## Panel 2 — Attack Timeline
```
index=* EventCode=4625 | timechart count span=1h
```
**Visualization:** Line Chart
**Purpose:** Shows when attacks happened — spikes indicate active brute force

---

## Panel 3 — Top Attacking IPs
```
index=* EventCode=4625 | stats count by Source_Network_Address | sort -count
```
**Visualization:** Bar Chart
**Purpose:** Identifies attacker source IP addresses

---

## Panel 4 — Security Events Overview
```
index=* | stats count by EventCode | sort -count
```
**Visualization:** Bar Chart
**Purpose:** Overview of all security events across the lab environment
