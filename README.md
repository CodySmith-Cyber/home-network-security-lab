# Home Network Security Lab

A hands-on home network defense project built on a repurposed laptop. The lab combines DNS filtering and query visibility, network intrusion detection, and encrypted remote access in a documented, reviewable security stack.

> **Project owner:** Cody Smith  
> **Focus areas:** IT support, network security, detection, documentation, and GRC  
> **Core platform:** Ubuntu Server, Docker, AdGuard Home, Suricata, and WireGuard

## Why I Built This Lab

I built this project to practice the work behind entry-level IT and cybersecurity roles: installing and organizing services, understanding network traffic, reviewing logs, documenting decisions, and clearly separating what a tool can detect from what it can actually stop.

The project uses a repurposed laptop as the lab server:

- **16 GB RAM**
- **1 TB storage**
- **Ubuntu Server**
- **Docker-based services**

## What the Lab Does

| Capability | Tool | Purpose |
|---|---|---|
| DNS filtering | AdGuard Home | Filters DNS requests and provides query logs for visibility into requested domains. |
| Intrusion detection | Suricata | Monitors traffic visible to the sensor and generates alerts for human review. |
| Secure remote access | WireGuard | Provides an encrypted VPN path for administering the lab. |
| Service organization | Docker | Runs and organizes the lab services on Ubuntu Server. |
| Documentation | Markdown | Records architecture, controls, review procedures, troubleshooting, and planned improvements. |

## Architecture at a Glance

```mermaid
flowchart LR
    CLIENTS["LAN clients"] -->|DNS queries| ADGUARD["AdGuard Home<br/>DNS filtering and query logs"]
    CLIENTS -->|Network traffic visible to the sensor| SURICATA["Suricata IDS<br/>Detect-only alerts"]
    ADGUARD --> UPSTREAM["Upstream DNS"]
    SURICATA --> REVIEW["Manual alert review"]
    ADMIN["Admin device<br/>&lt;ADMIN_HOST&gt;"] -->|Encrypted WireGuard tunnel| LAB["Lab server<br/>&lt;LAB_SERVER_IP&gt;<br/>Ubuntu Server + Docker"]
    LAB --> ADGUARD
    LAB --> SURICATA
    LAB -.->|Lab subnet placeholder| SUBNET["&lt;LAN_SUBNET&gt;"]
```

See [Architecture](docs/architecture.md) for the component breakdown, data flows, trust boundaries, and visibility limits.

## Detect vs. Respond — Read This First

**Suricata is configured for detection only.**

It can generate alerts about traffic patterns that match its rules, but in this lab it does **not**:

- Block traffic
- Terminate connections
- Quarantine devices
- Automatically contain an incident
- Replace a firewall or endpoint protection platform

AdGuard Home can filter DNS requests according to its configuration, but that is separate from Suricata's role. Suricata's output is evidence for **human review**, not an automated response mechanism.

This distinction is intentional. The project demonstrates monitoring and analysis without overstating the lab's enforcement or incident-response capabilities.

## What This Project Demonstrates

- Installing and organizing services on Ubuntu Server with Docker
- Understanding DNS as both a control point and a source of security telemetry
- Reviewing DNS query logs for unusual or unwanted activity
- Operating an IDS in detect-only mode
- Separating detection, analysis, and response responsibilities
- Providing remote administration through an encrypted VPN tunnel
- Mapping practical controls to the NIST Cybersecurity Framework
- Documenting scope, limitations, troubleshooting steps, and future improvements
- Sanitizing technical documentation before publication

## Repository Contents

| Document | Description |
|---|---|
| [Architecture](docs/architecture.md) | Components, data flows, trust boundaries, and visibility limits. |
| [Build Phases](docs/build-phases.md) | The implementation sequence used to organize the lab. |
| [NIST CSF Mapping](docs/nist-csf-mapping.md) | How the lab maps to NIST Cybersecurity Framework functions and categories. |
| [Monitoring and Weekly Review](docs/monitoring-and-weekly-review.md) | Recurring checks for services, DNS logs, IDS alerts, and documentation. |
| [Troubleshooting and Lessons Learned](docs/troubleshooting-and-lessons-learned.md) | Common failure points, diagnostic steps, and design lessons. |
| [Roadmap](docs/roadmap.md) | Future improvements that are **planned or under evaluation—not implemented**. |

## Scope and Limitations

- This is a home lab, not a production enterprise network.
- Suricata can only analyze traffic that is visible to its network interface.
- DNS logs do not show the full content of encrypted web traffic.
- A lack of alerts does not prove that a network is free of malicious activity.
- No production credentials, private keys, real internal addresses, or household traffic data are included in this repository.
- Examples use placeholders such as `<LAB_SERVER_IP>`, `<LAN_SUBNET>`, and `<ADMIN_HOST>`.

## Security and Privacy Note

DNS query logs can reveal sensitive information about devices and user behavior. Logs, screenshots, and configuration examples should be reviewed and sanitized before sharing. This public portfolio documents the design and operating process; it does not publish live household network data.

## Recruiter Summary

This project shows how I approach a technical build: start with a defined problem, use available hardware, select tools with clear roles, document the architecture, review the output, and state the limitations honestly. The result is not just a collection of installed tools—it is a small, documented security program for a home lab.
