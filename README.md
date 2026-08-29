# Snort IDS Setup & Wireshark Packet Analysis Lab

A hands-on network security lab focused on configuring **Snort 2.9 (IDS mode)** on Windows, writing custom detection rules, capturing live ICMP traffic, and analyzing raw PCAP files using **Wireshark**.

---

## 📌 Project Overview
- **Engine**: Snort 2.9 (Network Intrusion Detection System)
- **Protocol Monitored**: ICMP (Ping Traffic)
- **Analysis Tool**: Wireshark
- **Environment**: Windows 10/11 (Admin CMD / Npcap Driver)

---

## ⚙️ Configuration & Setup Steps

1. **Path Correction in `snort.conf`**:
   Configured relative directory paths to resolve Windows pathing conflicts (`C:\Snort\etc\c:\snort\...` errors):
   ```text
   var RULE_PATH ../rules
   var SO_RULE_PATH ../so_rules
   var PREPROC_RULE_PATH ../preproc_rules
   var WHITE_LIST_PATH ../rules
   var BLACK_LIST_PATH ../rules

Custom Detection Rule Creation:
Added a custom ICMP alert rule in C:\Snort\rules\local.rules:

alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)

Config Validation:
Tested configuration integrity before execution:

snort -i 4 -c C:\Snort\etc\snort.conf -T

🚀 Live Detection Execution
Executed Snort in real-time console alert mode:

snort -i 4 -c C:\Snort\etc\snort.conf -A console -l C:\Snort\log

Trigger Test:
Generated network activity in a separate terminal:

ping 8.8.8.8
Output:
Real-time alerts were triggered upon capturing ICMP Echo Requests & Replies:
[**] [1:1000001:1] ICMP Ping Detected [**] [Priority: 0] {ICMP} 10.65.203.122 -> 8.8.8.8

🔍 Wireshark Packet Analysis
Captured binary logs (snort.log.XXXXXXXXXX) were exported and analyzed in Wireshark:

ICMP Echo Request (Type 8, Code 0): Outgoing request payload verification.

ICMP Echo Reply (Type 0, Code 0): Response frame decoding and checksum validation (0x4d53).

Data Payload: Verified Windows 32-byte default payload structure (abcdefghijklmnopqrstuvw...).

🛡️ Security & Privacy Note
This lab was performed in a isolated, self-hosted testing environment. All raw PCAP files containing internal network session data have been excluded from this public repository via .gitignore.