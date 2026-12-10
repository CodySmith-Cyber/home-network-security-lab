# Roadmap

This roadmap separates future ideas from the current implementation. **Items in this document are planned, proposed, or under evaluation. They are not completed features and should not be read as current capabilities.**

## Current Baseline

The current lab is documented as:

- Repurposed laptop with 16 GB RAM and 1 TB storage
- Ubuntu Server
- Docker
- AdGuard Home for DNS filtering and query logs
- Suricata in detect-only mode
- WireGuard for encrypted remote access
- Markdown documentation for architecture, controls, monitoring, and troubleshooting

## Candidate Improvements

### Improve Traffic Visibility

**Problem:** Suricata can analyze only traffic visible to its interface.

**Candidate direction:**

- Evaluate a traffic-visibility design that gives the sensor a broader view of lab traffic
- Document the new data flow before changing the architecture
- Reassess privacy and retention before increasing collection

**Status:** Under evaluation. No additional sensor hardware or completed expanded-visibility phase is claimed.

### Centralize and Correlate Logs

**Problem:** DNS logs and IDS alerts are more useful when reviewed together, but manual correlation takes effort.

**Candidate direction:**

- Evaluate a centralized log view or lightweight analysis workflow
- Create a consistent review format for DNS and IDS evidence
- Add saved searches or dashboards only if they improve analysis rather than adding complexity

**Status:** Proposed.

### Formalize Backup and Recovery

**Problem:** The current portfolio mapping does not claim a dedicated, tested recovery capability.

**Candidate direction:**

- Define what configuration and documentation should be backed up
- Establish a restore procedure
- Test the restore and record the result before claiming a Recover control

**Status:** Proposed. No tested backup or restore capability is claimed yet.

### Improve Alert Tuning Documentation

**Problem:** Repeated alerts need consistent reasoning so tuning decisions do not become unexplained alert suppression.

**Candidate direction:**

- Add an alert-review record for recurring patterns
- Track the evidence used to classify an alert as expected, suspicious, inconclusive, or a likely false positive
- Record the reason for any future tuning decision

**Status:** Proposed documentation improvement.

### Add Segmentation Experiments

**Problem:** A small lab network offers limited opportunity to practice network segmentation and policy design.

**Candidate direction:**

- Evaluate a separate lab segment for experiments
- Document allowed and denied traffic paths before implementation
- Compare DNS and IDS visibility before and after the change

**Status:** Under evaluation. No segmented production design is claimed.

### Practice Incident Tabletop Exercises

**Problem:** Detection skills need a decision process, not just tools.

**Candidate direction:**

- Use hypothetical DNS and IDS findings as tabletop scenarios
- Practice documenting scope, evidence, uncertainty, escalation, and manual response decisions
- Keep scenarios clearly labeled as exercises rather than real incidents

**Status:** Proposed.

## Evaluation Criteria

Before adding a roadmap item to the current-state documentation, it should have:

1. A defined problem
2. A documented design
3. A privacy and security review
4. A working implementation
5. A verification step
6. Updated architecture and NIST CSF mapping
7. Sanitized evidence suitable for publication

Until those steps are complete, the item remains on this roadmap and is not described as an existing capability.
