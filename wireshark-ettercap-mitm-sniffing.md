# Network Sniffing — ARP Poisoning & MITM Attack with Wireshark and Ettercap

**Module:** Ethical Hacking and Incident Response (CT080-3-2-EHIR)  
**Type:** Individual Assignment  
**Date:** May 2026  
**Tools:** Wireshark, Ettercap, Nmap, Kali Linux, Python HTTP server  
**MITRE ATT&CK:** T1040 — Network Sniffing

---

## Overview

This lab demonstrates a complete man-in-the-middle (MITM) network sniffing attack in an isolated VMware environment, simulating how an attacker on a switched network can intercept plaintext credentials using ARP cache poisoning.

The scenario simulates a fictional financial services company, **NexaFinance Solutions**, whose internal network runs legacy applications without TLS encryption. The attack chain covers reconnaissance, ARP poisoning, traffic interception, credential extraction, and countermeasure analysis.

---

## Lab Environment

All three machines are connected to an isolated VMware Host-Only network (`192.168.186.0/24`). No traffic reaches any external network.

| Machine | OS | IP Address | Role |
|---------|-----|-----------|------|
| Kali Linux | Kali 2024 | 192.168.186.128 | Attacker — Wireshark, Ettercap |
| Windows 2000 | Windows 2000 Server | 192.168.186.129 | Target server — Telnet enabled |
| Windows XP | Windows XP SP3 | 192.168.186.130 | Victim workstation |

**IP forwarding enabled on Kali** (required for transparent MITM — without this, the attack breaks the victim's connectivity and becomes detectable):
```bash
cat /proc/sys/net/ipv4/ip_forward
# Output: 1
```

---

## Attack Methodology (MITRE ATT&CK T1040)

```
Reconnaissance → ARP Poisoning → Traffic Interception → Credential Extraction
```

1. **Reconnaissance** — Map network topology and identify live hosts and services (Nmap, ARP)
2. **ARP Poisoning** — Ettercap sends forged ARP replies to both victim and server, positioning Kali as MITM
3. **Traffic Interception** — Wireshark captures all traffic routed through Kali
4. **Credential Extraction** — HTTP POST requests analysed to extract plaintext credentials

---

## Phase 1 — Footprinting and Reconnaissance

### 1.1 Passive ARP Reconnaissance

Passive ARP discovery identifies hosts that have communicated on the local network without generating any active traffic — undetectable by standard network monitoring.

```bash
arp -n
```

**Results:**
```
Address           HWtype  HWaddress           Flags
192.168.186.129   ether   00:0c:29:7c:bc:c2   C     eth0   (Windows 2000)
192.168.186.130   ether   00:0c:29:7d:e6:5c   C     eth0   (Windows XP)
192.168.186.1     ether   00:50:56:c0:00:01   C     eth0   (Gateway)
```

Full network topology identified: gateway, Windows 2000 server, and Windows XP victim — all required for ARP poisoning targeting.

### 1.2 Active Network Discovery — Nmap Ping Sweep

```bash
sudo nmap -sn 192.168.186.0/24
```

**Results:** 5 live hosts confirmed — gateway (192.168.186.1), Windows 2000 (192.168.186.129), Windows XP (192.168.186.130), VMware DHCP server (192.168.186.254), and Kali itself.

---

## Phase 2 — Network Scanning

### 2.1 Service Enumeration on Windows 2000 (Target Server)

```bash
sudo nmap -sV -p 21,22,23,80,139,445 192.168.186.129
```

Initial scan showed only ports 139 and 445 (Windows file sharing) open. A full port scan was then run:

```bash
sudo nmap -sV -p- 192.168.186.129
```

**Open ports:** 135/tcp (msrpc), 139/tcp (netbios-ssn), 445/tcp (microsoft-ds), 1025/tcp (msrpc)

Telnet (port 23) was not yet active. It was manually enabled on the Windows 2000 server to demonstrate cleartext protocol risk.

### 2.2 Verify Telnet Activation

```bash
sudo nmap -sV -p 23 192.168.186.129
```

**Result:** `23/tcp open telnet Microsoft Windows 2000 telnetd` — confirmed.

Telnet transmits all data including usernames and passwords in cleartext, making it an ideal target for sniffing demonstrations.

### 2.3 Scan Windows XP (Victim)

```bash
sudo nmap -sV -p 21,22,23,80,139,445 192.168.186.130
```

**Open ports:** 139/tcp (netbios-ssn), 445/tcp (microsoft-ds). No HTTP or Telnet exposed on the victim machine.

---

## Phase 3 — ARP Poisoning MITM Attack

### 3.1 Launch Wireshark

Wireshark is launched on Kali and set to capture all packets on the `eth0` interface in promiscuous mode. This ensures all traffic routed through Kali after poisoning will be captured.

```bash
sudo wireshark
```

Capture started on `eth0`.

### 3.2 Configure Ettercap for Unified Sniffing

```bash
sudo ettercap -G
```

Ettercap launched in GUI mode with **Unified Sniffing** on `eth0`. This mode places the interface in promiscuous mode and enables ARP poisoning capabilities.

### 3.3 Host Discovery in Ettercap

Ettercap's host scanner identified all live hosts on the network, returning their IP and MAC addresses:

```
192.168.186.1    00:50:56:C0:00:01
192.168.186.129  00:0C:29:7C:BC:C2   (Windows 2000)
192.168.186.130  00:0C:29:7D:E6:5C   (Windows XP)
192.168.186.254  00:50:56:E6:30:1C
```

### 3.4 Set Targets

- **Target 1:** `192.168.186.130` (Windows XP — victim)
- **Target 2:** `192.168.186.129` (Windows 2000 — server the victim communicates with)

### 3.5 Execute ARP Poisoning

MITM → ARP Poisoning launched with **"Sniff remote connections"** enabled.

Ettercap sent forged ARP replies to both targets:
- Told Windows XP that `192.168.186.129` (Windows 2000) has Kali's MAC address
- Told Windows 2000 that `192.168.186.130` (Windows XP) has Kali's MAC address

Both machines updated their ARP caches, routing all traffic between them through Kali.

**Ettercap confirmation:**
```
ARP poisoning victims:
GROUP 1: 192.168.186.130  00:0C:29:7D:E6:5C
GROUP 2: 192.168.186.129  00:0C:29:7C:BC:C2
```

### 3.6 Verify Poisoned ARP Cache on Windows XP

Running `arp -a` on the Windows XP victim machine confirmed the attack was successful:

```
Interface: 192.168.186.130
Internet Address    Physical Address      Type
192.168.186.128     00-0c-29-3a-51-9c    dynamic    (Kali)
192.168.186.129     00-0c-29-3a-51-9c    dynamic    (SAME MAC as Kali — poisoned)
```

Both the gateway and Windows 2000 server now resolve to Kali's MAC address from the victim's perspective. All outbound traffic from Windows XP is being routed through Kali.

---

## Phase 4 — Target Application Setup

### 4.1 Create the NexaFinance Login Portal

A simulated corporate staff login portal was created on Kali to serve as the credential capture target:

```bash
mkdir -p ~/loginsite
cat > ~/loginsite/index.html << 'EOF'
<html>
<head><title>NexaFinance Solutions - Staff Portal</title></head>
<body>
<h2>NexaFinance Solutions - Staff Login</h2>
<form method="POST" action="login.php">
Username: <input type="text" name="username"><br><br>
Password: <input type="password" name="password"><br><br>
<input type="submit" value="Login">
</form>
</body>
</html>
EOF
```

### 4.2 Serve the Portal on Port 80

```bash
cd ~/loginsite && sudo python3 -m http.server 80
# Output: Serving HTTP on 0.0.0.0 port 80 (http://0.0.0.0:80/) ...
```

The portal is now accessible at `http://192.168.186.128` — Kali's IP address.

---

## Phase 5 — Credential Interception

### 5.1 Victim Visits the Portal

On Windows XP, Internet Explorer was used to navigate to `http://192.168.186.128`. The NexaFinance login form rendered successfully. The victim entered dummy lab credentials:

- **Username:** `john.smith`
- **Password:** `Finance@2026`

Due to ARP poisoning, all traffic from Windows XP is routed through Kali. The HTTP POST request was captured by Wireshark.

### 5.2 Analyse HTTP POST in Wireshark

Applied display filter to isolate the login request:

```
http.request.method == "POST"
```

Wireshark showed a single HTTP POST from `192.168.186.130` (Windows XP) to `192.168.186.128` (Kali — the portal host).

### 5.3 Follow TCP Stream — Extract Credentials

Right-click on the HTTP POST packet → Follow → TCP Stream:

```
POST /login.php HTTP/1.1
Accept: image/gif, image/x-xbitmap, image/jpeg, ...
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)
Host: 192.168.186.128
Content-Length: 41
Connection: Keep-Alive

username=john.smith&password=Finance@2026
```

**Plaintext credentials successfully intercepted:**
- Username: `john.smith`
- Password: `Finance@2026`

> **Note:** These are dummy lab credentials created specifically for this isolated VMware test environment. They do not represent real user accounts.

The `User-Agent` field confirms the request originated from Windows XP (MSIE 6.0, Windows NT 5.1).

---

## Critical Analysis

### Strengths of This Attack Technique

- **No software vulnerability exploited** — the attack succeeds purely because of ARP's lack of authentication, which cannot be patched
- **Victim remains connected** — with IP forwarding enabled on Kali, the victim's traffic is transparently forwarded to its destination; the victim experiences no disruption
- **No trace on victim machine** — once traffic is rerouted, Wireshark's capture phase leaves no process or file artefact on Windows XP
- **Scalable** — targeting the gateway instead of a single host would redirect traffic from all connected machines simultaneously

### Limitations

- **ARP poisoning is detectable** — the forged ARP reply phase generates network-visible anomalies. Dynamic ARP Inspection (DAI) and ARPwatch can detect and block this
- **Encryption defeats interception** — HTTPS, SSH, and TLS-encrypted traffic cannot be read in Wireshark even after successful ARP poisoning; only ciphertext is captured
- **Network-local only** — the attacker must already have a foothold on the internal network; this attack cannot be launched remotely
- **NTLM authentication** — Windows 2000's Telnet initially used NTLM, which doesn't transmit passwords in cleartext; the HTTP-based portal bypass was used to demonstrate credential capture

---

## Countermeasures

### Encryption
| Countermeasure | Effect |
|----------------|--------|
| HTTPS with TLS on all web applications | Credentials in Wireshark appear as ciphertext only — interception fails |
| Replace Telnet with SSH | SSH encrypts all traffic including authentication |
| VPN for internal communications | All traffic encrypted end-to-end |

### Network-Level Protections
| Countermeasure | Effect |
|----------------|--------|
| Dynamic ARP Inspection (DAI) | Validates ARP packets against a trusted binding table; blocks forged ARP replies from Ettercap |
| Port security / VLAN segmentation | Limits broadcast domains, reducing ARP poisoning reach |
| Static ARP entries for critical systems | Prevents ARP cache from being overwritten for gateways and servers |

### Detection and Monitoring
| Countermeasure | Effect |
|----------------|--------|
| ARPwatch | Alerts on unexpected IP-to-MAC address changes |
| Snort / Suricata IDS | Detects forged ARP reply patterns and MITM activity |
| Promiscuous mode detection | Identifies interfaces operating in promiscuous mode on the network |

### Key Insight
This lab proved that **a single misconfiguration** — HTTP instead of HTTPS on the login portal — was sufficient for complete credential compromise. No exploit, no CVE, no vulnerability scanner needed. Encryption is the primary and most effective defence.

---

## MITRE ATT&CK Mapping

| Technique | ID | Description |
|-----------|----|-------------|
| Network Sniffing | T1040 | Capturing network traffic to obtain credentials and sensitive data |
| ARP Cache Poisoning (implicit in T1040) | — | Redirecting traffic through attacker machine via forged ARP replies |

---

## Summary

| Phase | Action | Outcome |
|-------|--------|---------|
| Reconnaissance | `arp -n`, `nmap -sn` | Full network topology mapped |
| Scanning | `nmap -sV` | Open ports and services identified on all targets |
| ARP Poisoning | Ettercap Unified Sniffing + MITM | ARP cache of Windows XP poisoned; traffic rerouted through Kali |
| Verification | `arp -a` on Windows XP | Both 192.168.186.128 and 192.168.186.129 resolve to Kali's MAC |
| Interception | Wireshark HTTP POST capture | Dummy credentials captured in plaintext |
| Extraction | Follow TCP Stream | `username=john.smith&password=Finance@2026` visible in cleartext |
