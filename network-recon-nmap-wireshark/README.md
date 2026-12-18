# Network vulnerability and anomaly analysis with Nmap and Wireshark

> A simulated assessment of a small network: map it, find what's vulnerable, read the packet capture for signs of an attacker already inside, and recommend fixes.

| Scope | Recon | Traffic | Hosts found |
|---|---|---|---|
| 10.168.27.0/24 | Nmap intense scan | Wireshark PCAP | 6 active |

## Mapping the network

An Nmap intense scan of the /24 found six active hosts arranged in a star topology. A star is easy to manage and troubleshoot, but the central switch is a single point of failure: lose it and every host goes dark.

```
nmap -T4 -A -v 10.168.27.0/24
```

## Vulnerabilities

| Finding | Risk | Fix |
|---|---|---|
| FTP on port 21 (FileZilla) | Credentials and files cross the wire in plaintext | Replace with SFTP or SCP |
| Windows Server 2008 R2 | Out of support, no security patches | Upgrade to Server 2019 or later |
| OpenSSH 5.5p1 on two ports | Exposed to CVE-2023-38408 and a wider attack surface | Patch OpenSSH, close the extra port 9090 |

## Packet analysis

The capture told a story the port scan could not: someone was already doing reconnaissance.

- **Aggressive TCP SYN scanning** from `10.16.80.243`, the half-open pattern of a stealth scan.
- **Plaintext FTP logins and file transfers** from `10.168.27.10`, readable by anyone on the path.
- **Excessive ARP requests** from the same scanning host, a common precursor to ARP spoofing and man-in-the-middle attacks.

> **Why it matters:** The same source doing SYN scans and ARP sweeps is not a misconfigured printer. Correlating the two moves this from noise to a likely active threat.

## Mitigations

- **Scanning:** firewall rules, TCP wrappers and an IDS to detect and throttle reconnaissance.
- **FTP:** block it at the perimeter and move transfers to SFTP or SCP.
- **ARP:** static ARP entries for critical hosts and dynamic ARP inspection on the switch.

## Lessons learned

Active scanning tells you what *could* be attacked. Packet capture tells you what *is* happening. A real assessment needs both, and the most valuable findings come from connecting them.
