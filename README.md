# Security Labs

Hands-on labs across blue team and red team work: detection engineering in the cloud, network forensics, web application exploitation, and the homelab where I test everything before it touches production.

| Lab | Side | Tools | Summary |
|---|---|---|---|
| [Azure SIEM: RDP logon detection](azure-sentinel-rdp-detection/) | Blue | Azure, Microsoft Sentinel, KQL | A small cloud SOC with a custom analytics rule for interactive RDP logons ([rule](azure-sentinel-rdp-detection/rdp-logon-detection.kql)) |
| [Network vulnerability and anomaly analysis](network-recon-nmap-wireshark/) | Blue | Nmap, Wireshark | Mapping a /24, finding vulnerable services, and spotting a scanner already inside the network |
| [Broken access control in Juice Shop](owasp-juice-shop-access-control/) | Red | Burp Suite, DevTools, Kali | IDOR, role tampering and client-side controls: OWASP A01 three ways |
| [Homelab](homelab/) | Both | Proxmox, Wazuh | The test range behind everything else, plus its roadmap |

Each lab folder has its own README with the setup, the steps, the findings and what I'd do next.
