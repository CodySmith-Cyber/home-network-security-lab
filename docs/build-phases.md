# Build Phases

This document describes the implementation sequence for the home network security lab. The phases organize the work; they are not a claim that every future roadmap item has been completed.

## Phase 0 — Define the Lab and Inventory the Platform

**Objective:** Establish a bounded project on hardware already available.

**Platform:**

- Repurposed laptop
- 16 GB RAM
- 1 TB storage

**Work organized in this phase:**

- Define the lab as a learning and portfolio project
- Identify the host's role as the central lab server
- Keep the scope limited to DNS visibility, intrusion detection, secure remote access, and documentation
- Establish a sanitization rule for public material: placeholders only, with no private network details or secrets

**Output:** A defined platform and project scope.

## Phase 1 — Establish the Server Foundation

**Objective:** Prepare the host operating system and service platform.

**Components:**

- Ubuntu Server as the host operating system
- Docker as the service organization layer

**Design intent:**

- Keep the host role simple
- Run the security services as distinct components
- Make the stack easier to document, review, and explain

**Output:** A lab server ready to host separate DNS, IDS, and VPN services.

## Phase 2 — Add DNS Filtering and Query Visibility

**Objective:** Create a DNS control point and a useful source of security telemetry.

**Component:**

- AdGuard Home

**Capabilities organized in this phase:**

- DNS filtering
- DNS query logs
- A central place to review requested domains

**Operational question this phase answers:**

> Which domains are lab clients asking to reach, and which requests are being filtered?

**Output:** DNS filtering and query-log visibility.

## Phase 3 — Add Network Intrusion Detection

**Objective:** Add rule-based network detection without overstating enforcement capability.

**Component:**

- Suricata

**Operating mode:**

- **Detect only**

**Capabilities organized in this phase:**

- Inspection of traffic visible to the sensor
- Rule-based alert generation
- Human review of alerts and related context

**Explicit non-goal:**

Suricata is not used as an inline blocking or automated response tool in this lab.

**Operational question this phase answers:**

> What traffic visible to the sensor matches known or suspicious patterns, and what deserves human review?

**Output:** IDS alerts for manual triage.

## Phase 4 — Add Encrypted Remote Access

**Objective:** Provide a defined remote-administration path.

**Component:**

- WireGuard

**Capabilities organized in this phase:**

- Encrypted VPN tunnel for administration
- A documented remote-access path using `<ADMIN_HOST>` and `<LAB_SERVER_IP>` placeholders in public material

**Operational question this phase answers:**

> How can the lab be administered remotely without publishing or exposing unnecessary administrative details?

**Output:** Secure remote access through WireGuard.

## Phase 5 — Document, Review, and Improve

**Objective:** Turn installed tools into an explainable security project.

**Documentation produced for the portfolio:**

- Architecture and data-flow description
- NIST Cybersecurity Framework mapping
- Monitoring and weekly review procedure
- Troubleshooting guide and lessons learned
- Roadmap with future items clearly separated from the current implementation

**Operational questions this phase answers:**

- What does each tool actually do?
- What can it not do?
- How is its output reviewed?
- What evidence supports the control mapping?
- What should be improved next?

**Output:** A recruiter-readable portfolio project with honest scope and limitations.

## Current-State Summary

| Area | Current design |
|---|---|
| Host | Repurposed laptop with 16 GB RAM and 1 TB storage |
| Operating system | Ubuntu Server |
| Service platform | Docker |
| DNS | AdGuard Home filtering and query logs |
| Detection | Suricata in detect-only mode |
| Remote access | WireGuard |
| Response | Manual review and action only; no Suricata blocking or automated containment |
| Documentation | Architecture, controls, review, troubleshooting, and roadmap |

Future hardware, expanded traffic visibility, centralized logging, and recovery improvements belong in the [Roadmap](roadmap.md), not in the current-state description.
