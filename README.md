# 🛡️ SOC Network Lab

> Less theory, more packets.

A personal learning journey into SOC operations, network traffic analysis, threat detection and log analysis.

The goal is to go from knowing how to use Wireshark to actually knowing **what to look for**. This repo tracks my experiments, observations, scripts, investigations and occasional rabbit holes.

Mistakes are expected. Learning is the point.

## ⚙️ The Workflow

```mermaid
flowchart TD
    A[Network Traffic] --> B[Capture - Wireshark / tcpdump]
    B --> C[Packet Analysis]
    B --> D[Zeek / Suricata]
    D --> E[Logs & Alerts]
    C --> F[Investigation]
    E --> F
    F --> G[Python Automation]
    F --> H[Findings & Documentation]
    H --> I[Learn, Improve, Repeat]
```

## 📍 The Roadmap

| Topic | Tools | Status |
|---|---|---|
| Network Baseline | Wireshark, TShark | ✅ |
| DNS Analysis | dig, Wireshark | 🟡 |
| TCP Behaviour | Wireshark, netcat | 🔄 |
| HTTP & TLS | Wireshark, curl | ⏳ |
| Structured Log Analysis | Zeek, Python | ⏳ |
| Threat Hunting | Malicious PCAPs, Nmap | ⏳ |
| Detection Engineering | Suricata | ⏳ |
| Investigation & Automation | Python | ⏳ |

*Roadmap subject to change, depending on what rabbit hole I fall into next.*

---

Raw personal captures stay local. Sensitive identifiers are anonymised. All experiments are conducted in authorised environments.

**Status:** Learning in progress 🟢
