# Wireshark Network Traffic Analysis — XWorm RAT Infection

**Report ID:** PCAP-001  
**Category:** Network Traffic Analysis / Malware Detection  
**Tool:** Wireshark  
**PCAP File:** 2026-01-20-Xworm-infection-traffic.pcap  
**Analyst:** Michael Eziuzor  
**Date:** April 2026  
**Source:** malware-traffic-analysis.net  

---

## 1. Overview

This report documents the analysis of a real XWorm RAT infection captured 
in a network packet capture (PCAP) file. XWorm is a sophisticated Remote 
Access Trojan that gives attackers full control of an infected machine 
including keylogging, screen capture, file access, and remote command 
execution.

The analysis covers DNS interrogation, C2 communication identification, 
protocol evasion detection, and IOC extraction using Wireshark.

---

## 2. Environment

- **Tool:** Wireshark
- **PCAP File:** 2026-01-20-Xworm-infection-traffic.pcap
- **Infected Host:** 10.1.14.128
- **Internal DNS Server:** 10.1.14.2
- **Total Packets:** 1974+
- **Capture Duration:** ~30 seconds

---

## 3. DNS Analysis

**Filter Used:** `dns`

Only 5 DNS queries were observed in the entire capture — a low volume 
indicating targeted, deliberate communication rather than broad scanning.

| Packet | Domain Queried | Resolved IP | Purpose |
|--------|---------------|-------------|---------|
| 1 | res.cloudinary.com | 104.16.78.6 | Stage 1 payload delivery |
| 1469 | pub-3bc1de741f8149f49bdbafa703067f24.r2.dev | Cloudflare R2 | Stage 2 payload delivery |
| 1958 | berlin101.com | 158.94.209.180 | C2 domain resolution |

**Key Finding:** XWorm abused legitimate cloud platforms — Cloudinary 
and Cloudflare R2 — to deliver its payload, bypassing domain-based 
blocklists. This is a known technique used by modern malware to blend 
malicious traffic with legitimate cloud service usage.

---

## 4. C2 Communication Analysis

**Filter Used:** `ip.addr == 158.94.209.180`

Following DNS resolution of berlin101.com, the infected host established 
a TCP connection to the C2 server at 158.94.209.180.

**C2 Connection Details:**

| Field | Value |
|-------|-------|
| C2 Domain | berlin101.com |
| C2 IP | 158.94.209.180 |
| C2 Port | 6000 |
| Protocol Used | TCP with X11 disguise |
| Connection Type | Persistent bidirectional |

**Connection Timeline:**

| Packet | Time | Event |
|--------|------|-------|
| 1960 | 8.164034 | SYN — infected host initiated C2 connection |
| 1961 | 8.370392 | SYN/ACK — C2 server accepted connection |
| 1962 | 8.370747 | ACK — TCP handshake complete |
| 1963 | 9.772178 | X11 ListFontsWithInfo — C2 communication begins |
| 1973 | 30.629890 | X11 Unknown eventcode 49 — C2 command received |

---

## 5. Protocol Evasion Detection

**Filter Used:** `tcp.port == 6000`

**Critical Finding:** XWorm disguised its C2 traffic as X11 protocol 
— a display protocol normally used on Linux systems. Wireshark flagged 
the packets as **"Malformed Packet: X11"** confirming the traffic does 
not conform to legitimate X11 standards.

This is a deliberate evasion technique — by mimicking a known protocol, 
XWorm attempts to bypass protocol-based detection rules and blend in 
with legitimate traffic.

This technique maps to **MITRE ATT&CK T1001.001 — Data Obfuscation: 
Junk Data** and **T1571 — Non-Standard Port**.

---

## 6. Full Attack Chain

| Step | Activity | IOC |
|------|----------|-----|
| 1 | DNS query to Cloudinary | res.cloudinary.com |
| 2 | Payload downloaded from Cloudflare R2 | pub-3bc1de741f8149f49bdbafa703067f24.r2.dev |
| 3 | C2 domain resolved | berlin101.com → 158.94.209.180 |
| 4 | TCP connection established to C2 | 158.94.209.180:6000 |
| 5 | C2 communication via disguised X11 traffic | Malformed X11 packets |
| 6 | Attacker commands received | X11 eventcode 49 |

---

## 7. Indicators of Compromise (IOCs)

| IOC Type | Value |
|----------|-------|
| Infected Host IP | 10.1.14.128 |
| C2 Domain | berlin101.com |
| C2 IP | 158.94.209.180 |
| C2 Port | 6000 |
| Payload Domain 1 | res.cloudinary.com |
| Payload Domain 2 | pub-3bc1de741f8149f49bdbafa703067f24.r2.dev |
| Malware Family | XWorm RAT |

---

## 8. Wireshark Filters Used

| Filter | Purpose |
|--------|---------|
| `dns` | Identify all DNS queries and responses |
| `ip.addr == 158.94.209.180` | Isolate C2 traffic |
| `tcp.port == 6000` | Confirm C2 port and protocol evasion |

---

## 9. Recommendations

- Block C2 IP 158.94.209.180 at perimeter firewall immediately
- Block domain berlin101.com at DNS and web proxy level
- Isolate infected host 10.1.14.128 from the network
- Implement alerts for outbound connections on port 6000
- Deploy DNS monitoring to detect queries to newly registered domains
- Implement TLS inspection to detect malware abusing legitimate 
  cloud platforms
- Alert on X11 protocol traffic from Windows endpoints — X11 is 
  not a native Windows protocol and should never appear in Windows 
  network traffic
- Submit IOCs to threat intelligence platforms for broader detection

---

## 10. MITRE ATT&CK Mapping

| Technique | ID |
|-----------|----|
| Ingress Tool Transfer | T1105 |
| Web Service — Bidirectional Communication | T1102.002 |
| Non-Standard Port | T1571 |
| Data Obfuscation | T1001 |
| Remote Access Software | T1219 |

---

**Verdict:** Confirmed XWorm RAT Infection  
**C2 Active:** Yes — berlin101.com:6000  
**Analyst:** Michael Eziuzor | github.com/Eziuzor-SEC  
**Date:** April 2026
