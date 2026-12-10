# NIST Cybersecurity Framework Mapping

This mapping explains how the home network security lab relates to the six NIST Cybersecurity Framework (CSF) functions: **Govern, Identify, Protect, Detect, Respond, and Recover**.

The mapping is intentionally conservative. A tool is not treated as satisfying an entire function simply because it is installed. The notes identify what the lab supports, what evidence the project provides, and where the capability remains limited or manual.

## Summary Map

| CSF function | Lab support | Evidence in this repository | Limitation |
|---|---|---|---|
| Govern (GV) | Project scope, documented decisions, defined review process | README, architecture, build phases, weekly review procedure | Home-lab governance is informal and single-operator. |
| Identify (ID) | Inventory of the lab platform and major software roles; documented data flows | README, architecture, build phases | No enterprise asset-management system is claimed. |
| Protect (PR) | DNS filtering and encrypted remote administration | Architecture and build phases | Protections are limited to the documented lab controls. |
| Detect (DE) | DNS query logging and Suricata IDS monitoring | Architecture, monitoring procedure | Detection depends on log and traffic visibility. |
| Respond (RS) | Human review and manual follow-up | Monitoring procedure and Detect vs. Respond notes | Suricata does not block, quarantine, or automatically respond. |
| Recover (RC) | Documentation supports understanding the design and rebuilding it manually | Architecture and build phases | No dedicated backup, restore, or recovery capability is claimed as implemented. |

## Govern (GV)

### Relevant idea

Governance establishes scope, roles, priorities, and how cybersecurity work is organized.

### Lab application

- The project has a defined purpose: build a small home network defense lab for learning and portfolio evidence.
- The current-state scope is separated from future roadmap items.
- Public documentation follows a sanitization standard.
- A recurring review procedure defines how logs and alerts should be examined.

### Honest boundary

This is a personal lab governed by one operator. It should not be represented as an enterprise governance program.

## Identify (ID)

### Relevant categories

- **ID.AM-01 — Inventories of hardware managed by the organization are maintained**
- **ID.AM-02 — Inventories of software, services, and systems managed by the organization are maintained**
- **ID.AM-08 — Systems, hardware, software, services, and data are managed throughout their life cycles**

### Lab application

The documented platform inventory is deliberately small:

| Asset or service | Documented detail |
|---|---|
| Lab server | Repurposed laptop |
| Memory | 16 GB RAM |
| Storage | 1 TB |
| Host operating system | Ubuntu Server |
| Service platform | Docker |
| DNS service | AdGuard Home |
| Detection service | Suricata |
| Remote-access service | WireGuard |

The architecture document also identifies major data flows: DNS queries, IDS-visible traffic, alerts, and VPN administration.

### Honest boundary

The repository documents the lab's major components. It does not claim a complete enterprise configuration-management database or a full inventory of household devices.

## Protect (PR)

### Relevant categories

- **PR.AC-03 — Remote access is controlled and managed**
- **PR.DS-02 — The confidentiality, integrity, and availability of data-in-transit are protected** *(limited application to the WireGuard administration path)*

### Lab application

- WireGuard provides the encrypted remote-administration path.
- AdGuard Home applies DNS filtering to requests it processes.
- Docker separates the major services into distinct components.

### Honest boundary

- DNS filtering is not a complete web-security platform.
- WireGuard protects the VPN tunnel; it does not by itself prove that every endpoint or administrative practice is secure.
- No firewall, endpoint protection, identity platform, or enterprise access-control capability is claimed unless separately documented.

## Detect (DE)

### Relevant categories

- **DE.CM-01 — Networks and network services are monitored to find potentially adverse events**
- **DE.AE-02 — Potentially adverse events are analyzed to better understand associated activities**
- **DE.AE-03 — Information is correlated from multiple sources**

### Lab application

- Suricata monitors traffic visible to the sensor and generates alerts.
- AdGuard Home query logs provide DNS context that can be compared with IDS alerts.
- The weekly review procedure calls for a human to examine alerts, DNS activity, service health, and open follow-up items together.

### Honest boundary

- Detection is limited by sensor placement and encrypted traffic.
- DNS logs and IDS alerts are signals, not automatic proof of compromise.
- No alert totals, detection rates, or incident counts are claimed.

## Respond (RS)

### Lab application

Response in this lab is **manual**:

1. Review the Suricata alert or DNS activity.
2. Identify the affected client or service using sanitized internal notes.
3. Check related logs and timing.
4. Decide whether the activity is expected, unwanted, or needs further investigation.
5. Take any corrective action separately from Suricata.
6. Document the decision and outcome.

### Critical limitation

**Suricata does not respond in this design.** It does not block traffic, isolate a host, disable an account, or contain an incident. Calling the IDS an automated response control would be inaccurate.

## Recover (RC)

### Lab application

The architecture and build documentation preserve the knowledge needed to understand the lab's design and rebuild it manually if necessary.

### Honest boundary

No dedicated backup system, tested restore procedure, recovery-time objective, or recovery-point objective is claimed in the current-state mapping. Those items belong in the roadmap until they are implemented and tested.

## Control Interpretation for Interviews

A concise way to explain the project is:

> “I used NIST CSF to keep the project honest. AdGuard Home and WireGuard support Protect, Suricata and DNS logs support Detect, and my review process supports analysis. Response is manual—Suricata is detect-only—and I do not claim a mature Recover capability. That separation is part of the point of the project.”
