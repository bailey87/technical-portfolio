# Yu-An Chiou · Selected projects

- [Netfix](#netfix) · Network monitoring and alerting · iSpan International, 2026
- [Decentitle](#decentitle) · Front-end development · NTU FinTech Club, 2024

## Netfix

**Centralised monitoring for a team network lab** · [One-page case study (PDF)](Netfix_Case_Study.pdf)

I built the monitoring component of our team’s lab. My goal was to check whether a change in traffic on a DNS server would trigger an alert and whether I would receive a second message when the alert cleared.

### What I set up

- Configured LibreNMS to monitor CPU usage, memory and interface traffic via SNMP. The lab included Windows Server, Linux and a Cisco switch.
- Centralised Syslog messages in Splunk Enterprise so I could search device events by host and time.
- Configured Telegram notifications and tested the alert threshold with simulated DNS traffic.

### Following one alert through to recovery

On 24 April 2026, LibreNMS recorded a **DNS Traffic Anomaly** at **17:43:34**. The Telegram warning carried the same event timestamp. A recovery message recorded **17:55:04**, 11 minutes and 30 seconds later.

| LibreNMS inventory | LibreNMS alert history |
| --- | --- |
| ![Four devices and 38 ports in the lab inventory](assets/summary.png) | ![DNS Traffic Anomaly recorded at 17:43:34 between two other alerts](assets/alerts.png) |

| Telegram warning | Telegram recovery |
| --- | --- |
| ![DNS Traffic Anomaly rule](assets/warning-rule.png) | ![Recovered from DNS Traffic Anomaly](assets/recovery-rule.png) |
| ![Warning event at 17:43:34](assets/warning.png) | ![Recovery at 17:55:04 with an elapsed time of 11 minutes and 30 seconds](assets/recovery.png) |

The elapsed time measures how long the alert stayed active. The messages show that both notifications reached Telegram. Measuring delivery latency would require separate receipt timestamps.

### Interpreting a traffic graph

![LibreNMS view of aggregate inbound and outbound traffic on a Linux host](assets/traffic.png)

This separate dashboard example shows aggregate interface traffic. To identify which protocol accounted for a spike in a live investigation, I would check protocol-level records for the same interval.

*Screenshots are excerpts from my capstone presentation. I cropped out hostnames, network addresses and account details.*

## Decentitle

**Front-end developer · NTU FinTech Club**

I worked with another front-end developer on a recruitment dApp prototype. Our team explored how employers could verify applicants’ credentials against records issued on a blockchain.

The [DoraHacks project page](https://dorahacks.io/build/20687/) shows the interface designs and proposed verification process. The [team page](https://dorahacks.io/build/20687/team) lists my front-end contribution under the name **Bailey**.
