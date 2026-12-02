# Network Traffic Analysis & Detection Lab

![Tools](https://img.shields.io/badge/Tools-Wireshark%20%7C%20Suricata%20%7C%20Zeek%20%7C%20Nmap%20%7C%20Hydra-blue)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux%20%7C%20VMware-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A self-built virtual lab for capturing, analyzing, and detecting network attacks. Four attack scenarios were simulated against an intentionally vulnerable target, each investigated with packet analysis, cross-validated with two independent detection tools, and documented like a real incident report, including where my own detection rules failed and why.

## Why this project

Most beginner labs stop at "I ran Wireshark and saw a packet." This one goes a step further: every scenario pairs an attack with a **custom Suricata rule I wrote myself**, tests that rule against unrelated traffic to check for false positives, and cross-checks the result with **Zeek**, a second, independent tool. One scenario (beaconing) deliberately shows a detection rule that *didn't* work as intended, and explains why, which is a more realistic and more valuable finding than four scenarios that all "just worked."

## Lab Topology ┌─────────────────────────────────────────┐
                │         Host PC (VMware Workstation)    │
                |                                         │
                │ ┌─────────────┐       ┌───────────────┐ │[200~Internet ────────┼──▶│ Kali │ │ Metasploitable2│ │            
(NAT, updates) │ │ (Analyst) │◀─────▶│ (Target) │ │
│ │192.168.100.128│ │192.168.100.129│ │
│ └─────────────┘ └───────────────┘ │
│ │ │
│ └──── VMnet2 (Host-only) ────────┤
│ 192.168.100.0/24, isolated │
└─────────────────────────────────────────┘~
| Role | Machine | IP | Purpose |
|---|---|---|---|
| Analyst | Kali Linux | 192.168.100.128 | Traffic capture, attack simulation, detection engineering |
| Target | Metasploitable 2 | 192.168.100.129 | Intentionally vulnerable Linux host (FTP, SSH, HTTP, Samba, MySQL, etc.) |
| Network | VMnet2 (Host-only) | 192.168.100.0/24 | Isolated lab segment, no exposure to any real network |

## Tools Used

| Category | Tools |
|---|---|
| Capture | tcpdump, Wireshark, tshark |
| Attack simulation | nmap, Hydra, curl (custom beaconing script) |
| Detection (signature-based) | Suricata, with custom rules |
| Detection (behavioral/log-based) | Zeek (via Docker) |
| Version control | Git, GitHub |

## Scenarios

| # | Scenario | Attack Tool | Detection Method | Result | Report |
|---|---|---|---|---|---|
| 1 | Baseline traffic & cleartext credentials | ping, curl, FTP, Telnet | Wireshark (Follow TCP Stream) | FTP/Telnet credentials recovered in plaintext | [Report 01](reports/01-baseline-traffic.md) |
| 2 | Port & version scan | nmap -sS -sV | Default Suricata rules + custom rule (SID 1000001) + Zeek conn.log | Default rules caught nmap's HTTP fingerprint only; custom rule caught the SYN scan pattern itself | [Report 02](reports/02-nmap-syn-scan.md) |
| 3 | SSH brute force | Hydra (6-word wordlist) | Custom rule (SID 1000002) + Zeek ssh.log | Default rules missed it entirely; custom rule detected it with zero false positives across other captures | [Report 03](reports/03-ssh-bruteforce.md) |
| 4 | C2-style beaconing | Custom bash loop (20s interval) | Zeek interval analysis + custom rule (SID 1000003) | Zeek proved beaconing via exact 20.0s intervals; Suricata rule produced false positives, documented as a key limitation | [Report 04](reports/04-beaconing-simulation.md) |

## Key Findings

- **Signature rules alone are not enough.** Default Emerging Threats rules caught nmap's HTTP fingerprint but missed the SYN scan pattern, and missed SSH brute force entirely. Writing targeted custom rules closed both gaps.
- **Every custom rule was tested against unrelated traffic**, not just the attack it was built for. Rules 1000001 and 1000002 stayed silent on baseline and cross-scenario pcaps. Rule 1000003 did not, and that failure is documented rather than hidden.
- **Volume-based detection cannot distinguish attack patterns from each other.** The beaconing rule fired on a single ordinary page load, a scan burst, and the actual beacon, proving that request-count thresholds alone are unreliable. The real evidence for beaconing was Zeek's timestamp analysis: nine consecutive 20.0-second intervals, a pattern no human browsing session produces.
- **Two independent tools were used for every scenario** (Suricata for signatures, Zeek for connection-level logs), so no finding rests on a single tool's output.

## Skills Demonstrated

Packet capture & analysis · IDS/IPS rule writing (Suricata) · Network security monitoring (Zeek) · Attack simulation (nmap, Hydra) · Detection engineering & false-positive analysis · Incident-style documentation · MITRE ATT&CK mapping · Linux & VM lab engineering · Git/GitHub workflow

## MITRE ATT&CK Mapping

| Technique | ID | Scenario |
|---|---|---|
| Network Sniffing | T1040 | 1 |
| Unsecured Credentials | T1552 | 1 |
| Network Service Discovery | T1046 | 2 |
| Brute Force | T1110 | 3 |
| Valid Accounts | T1078 | 3 |
| Application Layer Protocol | T1071 | 4 |

## Repository Structurenetwork-traffic-analysis-lab/
├── README.md
├── pcaps/ # Raw packet captures for all 4 scenarios
├── rules/ # Custom Suricata rules (local.rules)
├── suricata-out/ # Suricata alert logs per scenario
├── zeek-out/ # Zeek connection/protocol logs per scenario
├── screenshots/ # Evidence: Wireshark, Suricata alerts, Zeek output
└── reports/ # Full write-up for each scenario (01-04)
## Reproducing This Lab

1. Build an isolated host-only network in VMware/VirtualBox (192.168.100.0/24).
2. Set up Kali Linux as the analyst machine with Wireshark, tcpdump, nmap, Hydra, Suricata, and Docker (for Zeek).
3. Deploy Metasploitable 2 as the target, on the same isolated network only.
4. Run each scenario's capture command (see individual reports in `reports/`), then analyze with Suricata (`rules/local.rules`) and Zeek.

## Limitations & Future Work

- All attacks were generated by me against my own lab, not sourced from real-world traffic. Adding a real malware pcap (e.g. from malware-traffic-analysis.net) would test these rules against authentic traffic.
- The beaconing rule needs a rewrite (content-matching instead of generic frequency counting) to be usable without false positives.
- No web-application attack scenario (SQLi/XSS via DVWA) yet, this would add an HTTP-layer analysis dimension.
- No centralized dashboard; adding Security Onion or an ELK stack would allow visualizing all four scenarios in one place.

---

*Built as a hands-on project to practice network traffic analysis, detection engineering, and incident documentation.*
