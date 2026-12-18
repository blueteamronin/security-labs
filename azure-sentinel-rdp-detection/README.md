# Azure SIEM: detecting suspicious RDP logins with Microsoft Sentinel

> A small security operations center built in Microsoft Azure to answer one question fast: who just logged in to this machine over RDP, and should they have?

| Platform | SIEM | Query language | MITRE ATT&CK |
|---|---|---|---|
| Microsoft Azure | Microsoft Sentinel | KQL | T1021.001 Remote Desktop |

## Why this lab

RDP is one of the most abused initial access paths on the internet. Exposed or weakly protected RDP lets an attacker log in as a real user and blend in. I wanted to build the detection side end to end: get Windows security logs into a SIEM, then write a rule that surfaces interactive remote logons by real accounts instead of system noise.

## Architecture

1. Windows 11 VM generates Security events
2. Azure Monitor Agent ships the logs
3. Data collection rule routes all Security events
4. Log Analytics workspace stores them
5. Sentinel analytics rule raises the alert

## Build steps

1. **Resource group.** One container for every resource in the lab so it can be torn down in one action.
2. **Virtual machine.** A Windows 11 VM on the Azure free trial, reachable over RDP, acting as the monitored endpoint.
3. **Log Analytics and Sentinel.** Created the workspace and enabled Microsoft Sentinel on top of it.
4. **Agent.** Installed the Azure Monitor Agent on the VM and verified it was heartbeating to the workspace.
5. **Data collection rule.** Configured the Windows Security Events connector to forward all security events from the VM.
6. **Detection.** Wrote and scheduled a custom analytics rule in KQL.

## The detection rule

Successful logons are Event ID `4624`. Logon type `10` is RemoteInteractive, which means RDP. Filtering out system and machine accounts leaves the logons a human analyst actually cares about.

```
SecurityEvent
| where EventID == 4624
| where LogonType == 10
| where Account !has "SYSTEM" and Account !endswith "$"
| project TimeGenerated, Computer, Account, IpAddress, LogonType
| sort by TimeGenerated desc
```

> **Result:** Logging in to the VM over RDP produced an incident in Sentinel with the account, source IP and timestamp, ready for triage.

## What I learned

- How Sentinel, Log Analytics, the Azure Monitor Agent and data collection rules fit together, and where ingestion breaks when one piece is misconfigured.
- Reading Windows logon events: what 4624 means, why logon type matters, and how much noise comes from service and machine accounts.
- Writing KQL that is specific enough to alert on and broad enough not to miss real activity.
- Why RDP deserves its own detections as an initial access vector.

## Next steps

- Enrich alerts with threat intelligence feeds to flag known-bad source IPs.
- Automate response with Logic Apps playbooks, such as disabling the account or isolating the VM.
- Add file integrity monitoring and NSG flow logs for network context.
- Scale out with more VMs and turn on UEBA for behavioral baselines.
