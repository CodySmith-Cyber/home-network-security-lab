# Monitoring and Weekly Review

## Purpose

Monitoring only helps if someone reviews the output. This procedure turns AdGuard Home query logs and Suricata alerts into a repeatable weekly review without overstating what the tools can prove.

## Monitoring Sources

| Source | What to review | What it can help answer |
|---|---|---|
| AdGuard Home query logs | Requested domains, filtered requests, repeated queries, and unexpected destinations | Which clients are requesting what, and what changed? |
| Suricata alerts | Alert name, timing, source and destination context, and related traffic | What traffic matched a detection rule, and does it need follow-up? |
| Docker service status | Whether the lab services are running | Is the monitoring stack itself healthy? |
| Review notes | Decisions, open questions, and configuration changes | What was checked, and what remains unresolved? |

## Weekly Review Checklist

### 1. Confirm the Lab Is Running

- Confirm the lab server is reachable through the approved administration path.
- Check that the Docker services are running.
- Note any service that was unavailable during the review period.
- Record storage pressure or log-growth concerns without publishing private details.

### 2. Review DNS Activity

In AdGuard Home:

- Review filtered DNS requests.
- Look for repeated queries that may indicate a misconfigured or overly chatty client.
- Look for domains that appear inconsistent with the client's expected use.
- Compare suspicious DNS activity with the approximate time of any related Suricata alert.
- Note items that are expected and require no action.

Questions to ask:

- Is this domain expected for the device?
- Is the request repeated more often than makes sense?
- Did the activity begin after a software or configuration change?
- Is there enough evidence to act, or only enough to keep watching?

### 3. Review Suricata Alerts

For each alert selected for review, record:

- Date and time of the alert
- Rule or alert name
- General traffic direction
- Whether the source appears to be a lab client, the lab server, or an external system
- Related DNS evidence, if any
- Assessment: expected, suspicious, inconclusive, or likely false positive
- Follow-up decision

Do not publish real household addresses, domains, or raw log excerpts in the public repository.

### 4. Correlate Before Concluding

A single alert is not a complete incident record.

Before calling activity malicious, check:

- Did the client request a related domain at about the same time?
- Is the behavior repeated or one isolated event?
- Is there a known application or service that explains it?
- Does the alert describe the traffic accurately, or could it be a false positive?
- What additional evidence would change the assessment?

Use “inconclusive” when the evidence is insufficient. That is a valid analyst conclusion.

### 5. Decide and Document the Response

Possible outcomes:

| Outcome | Meaning |
|---|---|
| No action | Activity is expected or adequately explained. |
| Monitor | Evidence is inconclusive; review again if the pattern continues. |
| Tune documentation | Add context so the same expected activity is easier to assess next time. |
| Investigate manually | Gather more evidence from the affected client or service. |
| Change configuration manually | Make a deliberate DNS, service, or access change outside Suricata. |

Suricata does not perform these actions automatically. In particular, it does not block or quarantine anything in this lab.

### 6. Close the Review

End each review with:

- Items reviewed
- Items requiring follow-up
- Configuration changes made
- Questions that remain open
- Date of the next review

## Review Log Template

```markdown
## Weekly Lab Review — <YYYY-MM-DD>

### Service health
- Lab server reachable: Yes / No
- Docker services reviewed: Yes / No
- Issues noted:

### DNS review
- Filtered activity reviewed: Yes / No
- Unexpected requests:
- Items assessed as expected:
- Items requiring follow-up:

### Suricata review
- Alerts reviewed: Yes / No
- Items assessed as expected:
- Items assessed as suspicious:
- Items assessed as inconclusive:
- Items assessed as likely false positives:

### Correlation notes
- Related DNS and IDS evidence:
- Additional evidence needed:

### Decisions
- No action:
- Monitor:
- Investigate manually:
- Configuration changed manually:

### Open items
- 
```

## Privacy and Sanitization

DNS logs can expose household behavior. Keep raw logs private. Public write-ups should:

- Use placeholders such as `<LAB_SERVER_IP>`, `<LAN_SUBNET>`, and `<ADMIN_HOST>`
- Remove household domains and device names
- Avoid raw packet captures and unsanitized screenshots
- Describe patterns in general terms rather than publishing private traffic

## Key Principle

**No alert does not mean no risk, and one alert does not automatically mean compromise.** The value of the review is the documented reasoning between the signal and the decision.
