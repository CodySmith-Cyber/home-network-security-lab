# Architecture

## Overview

The lab uses a repurposed laptop as a small security services host. Ubuntu Server provides the operating system, Docker organizes the services, and three security functions are layered around the lab network:

1. **AdGuard Home** for DNS filtering and query logging
2. **Suricata** for intrusion detection
3. **WireGuard** for encrypted remote administration

The design favors visibility and documentation. It does not present the lab as an enterprise security platform or an automated response system.

## Reference Diagram

```mermaid
flowchart TB
    subgraph LAN["Home lab network — &lt;LAN_SUBNET&gt;"]
        CLIENT["LAN client"]
        ROUTER["Router / gateway"]
        SERVER["Lab server<br/>Repurposed laptop<br/>16 GB RAM · 1 TB storage<br/>Ubuntu Server"]
        subgraph DOCKER["Docker services"]
            DNS["AdGuard Home<br/>DNS filtering<br/>Query logs"]
            IDS["Suricata<br/>IDS alerts<br/>Detect only"]
            VPN["WireGuard<br/>Encrypted remote access"]
        end
        CLIENT --> ROUTER
        CLIENT -->|DNS query| DNS
        CLIENT -.->|Traffic visible to the sensor| IDS
    end

    DNS --> UPSTREAM["Upstream DNS service"]
    ROUTER --> INTERNET["Internet"]
    ADMIN["Admin device<br/>&lt;ADMIN_HOST&gt;"] -->|WireGuard tunnel| VPN
    IDS --> ANALYST["Human review<br/>Triage and documentation"]
    DNS --> ANALYST
```

## Components

### Lab Server

- Repurposed laptop
- 16 GB RAM
- 1 TB storage
- Ubuntu Server host operating system
- Docker used to organize the lab services

The server address is represented in documentation as `<LAB_SERVER_IP>`. The lab subnet is represented as `<LAN_SUBNET>`.

### AdGuard Home

AdGuard Home is the lab's DNS control and visibility component.

**Responsibilities:**

- Receive DNS queries from configured clients
- Apply DNS filtering rules
- Record query logs for review
- Help identify repeated, unexpected, or unwanted domain requests

**Limits:**

- It sees DNS requests, not the full contents of encrypted application traffic.
- A client that does not use the lab DNS service may not appear in the same way in DNS logs.
- A blocked or allowed DNS request is only one piece of evidence; it is not a complete verdict on a device.

### Suricata

Suricata is the lab's network intrusion detection system.

**Responsibilities:**

- Inspect traffic visible to the sensor
- Match traffic against detection rules
- Produce alerts and event records for review

**Limits:**

- Suricata is operated in **detect-only** mode.
- It does not block traffic or perform automated containment in this design.
- It cannot inspect traffic that never reaches or is not visible to its interface.
- Encrypted payloads limit what can be determined from network traffic alone.

### WireGuard

WireGuard provides the encrypted remote-access path for lab administration.

**Responsibilities:**

- Establish an encrypted tunnel between an authorized admin device and the lab
- Reduce the need to expose administrative services directly
- Provide a defined remote-administration path

The admin endpoint is documented only as `<ADMIN_HOST>`. No keys, peer details, or endpoint information are published.

### Docker

Docker provides a consistent way to organize the lab services on the Ubuntu Server host. It also makes the service boundaries easier to document: DNS, detection, and VPN access are separate components rather than one undifferentiated installation.

## Data Flows

### DNS Flow

1. A lab client issues a DNS query.
2. AdGuard Home receives and evaluates the query.
3. The query is recorded in the DNS log.
4. Allowed queries continue to the configured upstream DNS path.
5. Filtered queries are handled according to the AdGuard Home configuration.

### Detection Flow

1. Network traffic becomes visible to the Suricata sensor.
2. Suricata compares the traffic with its detection rules.
3. Matching traffic produces an alert or event record.
4. A human reviews the alert in context and documents any follow-up.

There is no automated blocking step in this flow.

### Remote Administration Flow

1. The admin device establishes a WireGuard tunnel.
2. Administrative access occurs through the encrypted tunnel.
3. Administrative changes should be documented in the project notes or change log.

## Trust Boundaries

| Boundary | Description | Design consideration |
|---|---|---|
| Client to DNS service | Clients depend on AdGuard Home for name resolution and filtering. | DNS is a control point and a sensitive telemetry source. |
| Network to IDS sensor | Suricata can analyze only traffic it can see. | Sensor placement determines visibility. |
| Admin device to lab server | Remote access crosses from outside the local network into the lab. | Use the WireGuard tunnel and publish no credential material. |
| Lab to public documentation | Portfolio material leaves the private lab environment. | Sanitize addresses, names, logs, screenshots, and configuration details. |

## Detect vs. Respond

| Function | In this lab |
|---|---|
| Detect | Suricata alerts and AdGuard Home query logs provide signals for review. |
| Analyze | A human checks context, timing, affected device information, and related logs. |
| Respond | Any action is manual and outside Suricata. Suricata itself does not block or contain. |
| Recover | No dedicated recovery platform is claimed. Documentation supports understanding and rebuilding the lab design. |

## Sanitization Standard

Public examples must use placeholders and generic labels only:

- `<LAB_SERVER_IP>` instead of a server address
- `<LAN_SUBNET>` instead of a network range
- `<ADMIN_HOST>` instead of an admin device name or address
- Generic labels such as “LAN client,” “router / gateway,” and “lab server”

Do not publish private keys, credentials, live configuration secrets, household domains, or unsanitized log excerpts.
