# Yu-An Chiou · Selected technical projects

| Project | My role | Organisation |
| --- | --- | --- |
| [Netfix](#netfix) | Network monitoring, log collection and alert testing | iSpan International · 2026 |
| [Decentitle](#decentitle) | Front-end development | NTU FinTech Club · 2024 |

## Netfix

**Centralised network monitoring and alerting** · [One-page case study (PDF)](Netfix_Case_Study.pdf)

For our team capstone, I set up monitoring for three physical devices. I then simulated a spike in DNS traffic and verified that I received a Telegram warning when traffic rose and a recovery message when the alert cleared.

### Network architecture

```mermaid
flowchart TD
    W["Windows Server"] --> L["LibreNMS host<br/>SNMP metrics and device logs"]
    D["Linux DNS server"] --> L
    C["Cisco switch"] --> L
    L -->|Forwarded logs| S["Splunk Enterprise"]
    L -->|Warnings and recovery messages| T["Private Telegram chat"]
```

I configured LibreNMS to poll the devices over SNMP for CPU, memory and interface traffic data. The same host collected device logs and forwarded Syslog messages to Splunk Enterprise, where I could search by host and time. The inventory lists four devices because it includes the LibreNMS host itself.

### DNS traffic test

On 24 April 2026, LibreNMS and Telegram recorded the same event time for **DNS Traffic Anomaly**. The warning at **17:43:34** and recovery at **17:55:04** showed that the alert remained active for **11 minutes and 30 seconds**.

| LibreNMS inventory | LibreNMS alert history |
| --- | --- |
| ![Four devices and 38 ports in the lab inventory](assets/summary.png) | ![DNS Traffic Anomaly recorded at 17:43:34 between two other alerts](assets/alerts.png) |

| Telegram warning | Telegram recovery |
| --- | --- |
| ![DNS Traffic Anomaly rule](assets/warning-rule.png) | ![Recovered from DNS Traffic Anomaly](assets/recovery-rule.png) |
| ![Warning event at 17:43:34](assets/warning.png) | ![Recovery at 17:55:04 with an elapsed time of 11 minutes and 30 seconds](assets/recovery.png) |

### What the traffic graph can tell us

![Aggregate inbound and outbound interface traffic on a Linux host](assets/traffic.png)

This graph comes from a separate monitoring interval. It shows how much traffic crossed the interface. To determine whether DNS accounted for a spike, I would check protocol-level records for the same period.

### What I would change

In this lab, log delivery to Splunk depended on the LibreNMS host. I would have each device send logs directly to a Splunk input while LibreNMS continued polling over SNMP. To test that change, I would take the monitoring host offline and check whether new events from all three devices still appeared in Splunk.

*I cropped the screenshots from my capstone slides to remove hostnames, network addresses and account details.*

## Decentitle

**Front-end development · Recruitment and credential verification**

As one of two front-end developers, I helped build the user interface for a decentralised recruitment app (dApp). Our team designed the prototype so employers could check a candidate’s credentials against the issuer’s blockchain records.

The [DoraHacks project page](https://dorahacks.io/build/20687/) shows the interface designs and proposed verification process. The [team credits](https://dorahacks.io/build/20687/team) list me as **Bailey**.
