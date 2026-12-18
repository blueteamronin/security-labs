# The homelab: where things break first

> Every remediation script I write for production gets run somewhere safe first. This is that somewhere: a Proxmox host running my test range, with Wazuh watching all of it.

| Hypervisor | SIEM / XDR | Purpose | Status |
|---|---|---|---|
| Proxmox VE | Wazuh | Test range | Actively growing |

## Why a homelab

Production is the wrong place to find out a PowerShell script behaves differently under SYSTEM than under your own account, or that an agent install fails silently. A homelab gives me a place to break things on purpose, watch what the logs show, and only then ship.

## The stack

1. Proxmox VE hosts the VMs and snapshots
2. Windows and Linux guests act as endpoints
3. Wazuh agents collect logs and integrity data
4. Wazuh manager correlates and alerts

- **Proxmox VE** for virtualization, with snapshots so any experiment can be rolled back in seconds.
- **Wazuh** as the open-source SIEM and XDR layer: log collection, file integrity monitoring, vulnerability detection and alerting.

## How I use it

- Dry-running remediation and agent deployment scripts before they go to real endpoints.
- Generating attacker-like activity and checking whether the SIEM actually catches it.
- Learning new tools hands-on instead of from slides.

## Roadmap

- Segment the lab network and add a firewall VM between zones.
- Stand up a small Active Directory domain to practice identity attacks and detections.
- Map Wazuh detections to MITRE ATT&CK and track coverage.

> **Build log:** This page grows with the lab. Diagrams, configs and lessons learned get added as each piece goes in.
