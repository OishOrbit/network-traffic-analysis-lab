# Report 03: SSH Brute Force Detection

## Objective
Simulate a credential brute-force attack against Metasploitable 2's SSH service (192.168.100.129) from Kali (192.168.100.128), and test whether it can be detected.

## What I did
Used a 6-word custom wordlist against the `msfadmin` account:
```
hydra -l msfadmin -P ~/wordlist.txt -t 4 ssh://192.168.100.129
```
Metasploitable's SSH server uses legacy algorithms (OpenSSH 4.7p1, 2008), so `~/.ssh/config` was configured with compatibility options (diffie-hellman-group1-sha1, ssh-rsa, older ciphers/MACs) to allow Hydra to connect at all.

Hydra found a valid password on the first full pass: `msfadmin / msfadmin`.

## Evidence
- 6 individual SSH connections recorded by Zeek, one per password attempt, all from 192.168.100.128 to 192.168.100.129:22
- Each connection completed a full SSH handshake (SSH-2.0-libssh_0.12.2 to SSH-2.0-OpenSSH_4.7p1, diffie-hellman-group1-sha1 key exchange)

![Zeek SSH brute force logs](../screenshots/zeek-ssh-bruteforce.png)

## Detection
**Default rules (Emerging Threats):** no alerts fired on the SSH brute-force capture. Signature-based rules did not flag repeated login attempts on their own.

**Custom rule (SID 1000002):**
```
alert tcp any any -> $HOME_NET 22 (msg:"LAB Possible SSH brute force"; flow:to_server; flags:S; threshold:type both, track by_src, count 4, seconds 20; classtype:attempted-recon; sid:1000002; rev:1;)
```
Fires when one source opens 4 or more SSH connection attempts within 20 seconds.

| Capture | Custom rule alert |
|---|---|
| ssh-bruteforce.pcap | Fired (192.168.100.128:51414 → 192.168.100.129:22) |
| baseline.pcap | Silent |
| nmap-scan.pcap | Silent |

![Suricata SSH brute force alert](../screenshots/suricata-ssh-bruteforce.png)

## Limitations
- The rule counts SYN packets to port 22, not failed logins specifically, so it cannot distinguish a brute force from several legitimate SSH sessions opened quickly.
- A slow brute force (fewer than 4 attempts per 20 seconds) would evade this threshold.
- Tested with a 6-word list over a few seconds; a large real-world wordlist run over hours would need log-based detection (failed auth counts) rather than connection-rate alone.

## Recommendation
Pair connection-rate detection with authentication log monitoring (failed login counts per account) for more reliable brute-force detection, and enforce account lockout or rate-limiting on SSH itself.

## MITRE ATT&CK
T1110 (Brute Force), T1078 (Valid Accounts) — default/weak credentials were the root cause
