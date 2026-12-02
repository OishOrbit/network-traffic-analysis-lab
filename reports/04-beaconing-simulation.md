# Report 04: Beaconing Simulation and Interval Analysis

## Objective
Simulate C2-style beaconing (regular, automated check-ins) from Kali to Metasploitable's web server, and compare two detection approaches: a Suricata frequency rule versus Zeek-based timing analysis.

## What I did
Ran 10 HTTP requests to 192.168.100.129 at a fixed 20-second interval:
```
for i in $(seq 1 10); do curl -s http://192.168.100.129/ > /dev/null; sleep 20; done
```

## Evidence: interval regularity (Zeek)
Extracted connection timestamps from conn.log and calculated the gap between each request:
```
20.0, 20.0, 20.0, 20.0, 20.0, 20.0, 20.0, 20.0, 20.0
```
Every interval was exactly 20.0 seconds. This level of regularity does not occur in normal human browsing and is the classic signature of automated beaconing.

![Beaconing detection evidence](../screenshots/beaconing-detection.png)

## Detection: Suricata custom rule
```
alert http any any -> $HOME_NET 80 (msg:"LAB Possible beaconing - repeated HTTP requests to same host"; flow:to_server; threshold:type both, track by_src, count 5, seconds 120; classtype:trojan-activity; sid:1000003; rev:1;)
```

| Capture | Rule fired? |
|---|---|
| beaconing.pcap | Yes |
| baseline.pcap (single curl request) | Yes (false positive) |
| nmap-scan.pcap | Yes |

## Key finding: the Suricata rule is not specific enough on its own
The rule fired on all three captures, including a single ordinary page load. This shows it was likely counting individual TCP segments or app-layer events rather than distinct requests, so volume alone is not a reliable way to detect this traffic pattern.

**This is the main lesson of this scenario:** a frequency-threshold signature cannot distinguish a one-time page load, a fast scanning burst, and slow periodic beaconing. The actual evidence that proves beaconing is the *interval regularity* shown by the Zeek timestamp analysis, not a Suricata alert. This matches real-world practice, where C2 beaconing is typically caught by behavioral/statistical tools (like Zeek + RITA, or NetFlow interval analysis) rather than static signatures.

## Limitations
- Only one interval length (20s) was tested; real malware often adds random jitter, which would require measuring variance/standard deviation rather than exact matches.
- The Suricata rule would need rewriting (e.g., using a specific content match on the request rather than generic HTTP protocol matching) to be usable without false positives.
- Sample size is small (9 intervals); production detection would use many more data points.

## Recommendation
Use connection-interval analysis (mean and standard deviation of time between connections to the same destination) as the primary detection method for beaconing, and treat simple request-count signatures as a weak supporting signal only.

## MITRE ATT&CK
T1071 (Application Layer Protocol), T1105 (Ingress Tool Transfer context — simulated C2 check-in behavior)
