<div align="center">

# 🛡️ Hunting NetSupport RAT with Suricata

**Network intrusion detection lab: from raw PCAP to identified victim, C2 server and custom detection rules**

![Suricata](https://img.shields.io/badge/Suricata-8.0.9-EF3B2D?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Rules](https://img.shields.io/badge/ET_Open-53k%2B_rules-1f6feb?style=for-the-badge)
![Answers](https://img.shields.io/badge/Official_answers-5%2F5-2ea043?style=for-the-badge)

</div>

---

## 🎯 Overview

A Windows host in an Active Directory network is talking to a suspicious server. Using a 30,182-packet capture, this project investigates the incident, identifies the victim and writes custom Suricata rules to detect it.

## 🔗 Attack chain

```mermaid
flowchart LR
    A["💻 DESKTOP-5OMVI3L<br/>10.11.10.147"] -->|"18:21:50 PowerShell GET"| B["🌐 vericheckusgo.com<br/>96.62.224.200"]
    A -->|"18:21:59 GET /5555.mp4"| B
    A -->|"18:22:07 HTTP POST on 443"| C["☠️ NetSupport RAT C2<br/>93.152.209.36"]
```

*Times are UTC, 2026-11-10.*

## 🔍 Findings

| Indicator | Value |
|---|---|
| Infected IP | `10.11.10.147` |
| MAC address | `00:12:f0:e5:17:43` |
| Hostname | `DESKTOP-5OMVI3L` |
| User account | `edward.winslow` |
| C2 server | `93.152.209.36:443` |
| Delivery domain | `vericheckusgo.com` (`96.62.224.200`) |

**256 alerts** analysed, including **125 NetSupport check-ins**, about one per minute.

## ⚔️ MITRE ATT&CK mapping

| Technique | ID | Evidence |
|---|---|---|
| PowerShell | T1059.001 | PowerShell User-Agent |
| Web protocols | T1071.001 | HTTP POST to the C2 |
| Remote access software | T1219 | NetSupport signatures |

## 🧩 Custom rules

See [`rules/custom.rules`](rules/custom.rules).

| SID | Detects | Result |
|---|---|---|
| 1000001 | Cleartext HTTP POST on port 443 | ✅ 3 alerts (limited to 1 per hour) |
| 1000002 | PowerShell request to the delivery domain | ✅ 1 alert |

![Custom alerts](screenshots/13-custom-alerts.png)

## 📸 Investigation walkthrough

### 1. Alert overview
![Top alerts](screenshots/08-top-alert.png)

### 2. C2 beaconing
![NetSupport traffic](screenshots/09-netsupport.png)

### 3. Victim identification
![Victim](screenshots/10-victime.png)

### 4. Initial delivery
![Download](screenshots/11-download.png)

<details>
<summary><b>⚙️ Setup screenshots</b></summary>

![Version](screenshots/01-version.png)
![Rules update](screenshots/02-rules.png)
![Configuration](screenshots/05-config.png)
![Configuration test](screenshots/04-config-test.png)
![PCAP run](screenshots/07-run.png)

</details>

## 🧠 Analyst notes

- **False positive:** `Packed Executable Download` points to a Microsoft Defender update from Windows Update.
- **Detection gap:** no alert named the `5555.mp4` download. The exercise author notes the file is not malicious on its own.
- **Recommended response:** isolate the host, block both IPs and the domain, reset the user's password and reimage the machine.

## 🚀 Reproduce

```bash
sudo suricata-update
sudo suricata -c /etc/suricata/suricata.yaml -S rules/custom.rules -r exercise.pcap -l logs/ -k none
cat logs/fast.log
```

## 📚 Source

Traffic capture: [Malware-Traffic-Analysis.net, "The Lucky Turkey"](https://www.malware-traffic-analysis.net/2026/11/10/index.html). The PCAP is not redistributed here.
