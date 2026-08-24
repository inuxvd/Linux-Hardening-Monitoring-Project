# Linux-Hardening-Monitoring-Project

# Linux Hardening & Monitoring Project  
### Author: Inoel Vargas
### Date: August 2026  
### Objective: Transform a default Linux VM into a CIS‑aligned, SOC‑monitored endpoint

---

## 📌 Overview
This project documents the full hardening and monitoring process applied to an Ubuntu Linux virtual machine.  
The goal was to reduce the attack surface, strengthen privilege boundaries, and implement SOC‑grade visibility using auditd.

This work demonstrates practical skills in:
- Linux security
- Blue team operations
- Detection engineering
- Privilege escalation analysis
- System hardening
- Log monitoring

---

## 🔐 Phase 1 — Service & Network Hardening

### ✔ Disabled unnecessary services
- Bluetooth
- Legacy/unused daemons
- Verified via `systemctl list-unit-files`

### ✔ Firewall configuration
- Enabled UFW
- Default deny inbound
- Allowed SSH only
- Logged firewall events

### ✔ SSH hardening
- Disabled root login
- Disabled password authentication
- Enforced key‑based authentication
- Changed SSH port
- Rate‑limited SSH attempts
- Restricted SSH user group
- Configured strong ciphers

---

## 🧱 Phase 2 — Filesystem & Privilege Hardening

### ✔ Home directory permissions
Set to `700` to prevent lateral movement.

### ✔ /var/log protection
Restricted to root to prevent log tampering.

### ✔ Cron restrictions
Created `/etc/cron.allow` to limit cron usage to root.

### ✔ Systemd restrictions
Locked service creation directories to prevent unauthorized persistence.

### ✔ Core dump disabling
Disabled kernel core dumps to prevent memory leakage of secrets.

### ✔ Compiler restrictions
Restricted `gcc` and `make` to prevent on‑host malware compilation.

### ✔ SUID audit
Performed full SUID enumeration:
- Verified all SUID binaries
- Identified VMware, VirtualBox, Snap, and system binaries
- No malicious or unexpected SUID binaries found
- Confirmed compliance with CIS benchmarks

---

## 📡 Phase 3 — Monitoring & Detection Engineering

### ✔ Installed auditd
Enabled kernel‑level auditing and configured log rotation.

### ✔ Added custom audit rules
Monitored:
- SUID execution  
- sudo usage  
- passwd & shadow access  
- DNS & network config changes  
- cron & systemd persistence  
- critical binaries  
- audit configuration  
- system identity changes  
- root command execution  

### ✔ Validated monitoring
Used:
- `ausearch`
- `aureport`

Confirmed logs for:
- privilege escalation
- file access
- configuration changes
- authentication events

---

## 🛡 Security Outcomes

- Reduced attack surface  
- Strengthened privilege boundaries  
- Improved system integrity  
- Enabled SOC‑grade detection  
- Created a fully monitored endpoint  
- Demonstrated real‑world blue team skills  

---

## 🧠 Skills Demonstrated

- Linux hardening  
- SSH security  
- Privilege escalation analysis  
- SUID auditing  
- Detection engineering  
- auditd configuration  
- Log analysis  
- System integrity protection  
- Troubleshooting & recovery  

---

## 📁 Project Status
**Completed — August 2026**  
This VM now behaves like a real enterprise endpoint monitored by a SOC.

