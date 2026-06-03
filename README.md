# Network Security Labs

Hands-on network security labs covering offensive techniques and defensive countermeasures, conducted as part of my BSc (Hons) Computer Science (Cyber Security) studies at Asia Pacific University.

These labs demonstrate real-world attack techniques in isolated, controlled environments alongside analysis of detection and prevention strategies.

---

## Labs

| Lab | Focus | Tools | Date |
|-----|-------|-------|------|
| [Network Sniffing — Wireshark & Ettercap MITM Attack](./wireshark-ettercap-mitm-sniffing.md) | ARP poisoning, MITM, credential interception, packet analysis | Wireshark, Ettercap, Nmap, Kali Linux | May 2026 |

---

## Tools Used

- **Wireshark** — packet capture and protocol analysis
- **Ettercap** — ARP poisoning and MITM attack execution
- **Nmap** — network reconnaissance and service enumeration
- **Kali Linux** — attack platform
- **Python HTTP server** — simulated target web application

---

## Skills Demonstrated

- Network reconnaissance (passive ARP scanning, Nmap ping sweep and service enumeration)
- ARP cache poisoning and MITM attack execution
- IP forwarding configuration for transparent traffic interception
- Packet capture and HTTP POST analysis in Wireshark
- TCP stream reconstruction and plaintext credential extraction
- MITRE ATT&CK framework mapping (T1040 — Network Sniffing)
- Security countermeasure analysis (HTTPS, SSH, Dynamic ARP Inspection, DAI, ARPwatch)

---

## Environment

All labs were conducted in fully isolated VMware Host-Only network environments. No real credentials or live systems were used. All captured credentials are dummy lab values created specifically for the test environment.

---

## Legal & Ethical Notice

All techniques demonstrated in these labs were performed in isolated test environments with no connection to live networks or real systems. This work is conducted strictly for educational purposes within the scope of ethical hacking coursework.
