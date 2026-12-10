# Troubleshooting and Lessons Learned

This document serves two purposes:

1. Provide a diagnostic path for common lab problems.
2. Record the design lessons that make the project useful as portfolio evidence.

The troubleshooting entries are procedures, not claims that every listed failure has occurred.

## Troubleshooting Guide

### DNS Resolution Fails for Lab Clients

**Check:**

1. Confirm the lab server is running.
2. Confirm the AdGuard Home service is running in Docker.
3. Confirm the client is configured to use the lab DNS service.
4. Check whether the problem affects one client or multiple clients.
5. Review AdGuard Home logs for service errors or malformed requests.

**Interpretation:**

- One affected client points first to that client's DNS configuration.
- Multiple affected clients point first to the DNS service, server, or network path.

### A Client Does Not Appear as Expected in DNS Logs

**Possible causes:**

- The client is not using AdGuard Home for DNS.
- The client or application is using a different DNS path.
- The client was inactive during the review period.
- Log filtering or the selected time range is hiding the activity.

**Lesson:** Missing DNS evidence is not proof that a device generated no traffic. It may only prove that the traffic did not pass through the monitored DNS path.

### Suricata Produces No Alerts

**Check:**

1. Confirm the Suricata service is running.
2. Confirm it is monitoring the intended interface.
3. Confirm rules are loaded.
4. Confirm the review period and log location are correct.
5. Consider whether the sensor can actually see the traffic being investigated.

**Interpretation:**

No alerts can mean no rule matched. It does **not** prove that no suspicious activity occurred.

### Suricata Produces Repeated Low-Value Alerts

**Check:**

1. Identify the application or device behavior triggering the rule.
2. Compare the alert time with DNS logs and known activity.
3. Determine whether the rule is detecting real risk, expected behavior, or an overly broad pattern.
4. Document the reasoning before changing any tuning.

**Lesson:** Alert volume is not the same as security value. Tuning should be deliberate and documented; suppressing alerts just to make the console quieter destroys evidence.

### Suricata Alert Appears Serious but Context Is Missing

**Check:**

- What device generated or received the traffic?
- Was there a related DNS request?
- Is the behavior repeated?
- Is there a legitimate application that explains it?
- What endpoint or application evidence would confirm the network finding?

**Lesson:** Network detection often identifies a lead, not a final conclusion. Correlation and endpoint context matter.

### WireGuard Connects but Administration Fails

**Check:**

1. Confirm the tunnel is established.
2. Confirm the admin device is using the intended lab route.
3. Confirm the target is the lab server placeholder documented internally as `<LAB_SERVER_IP>`.
4. Confirm the administrative service is running on the server.
5. Review whether a local network conflict or routing problem is sending traffic somewhere else.

**Do not troubleshoot by publishing keys, peer configuration, or endpoint details.** Those materials stay private.

### A Docker Service Is Unavailable

**Check:**

1. Identify which service is affected.
2. Review the container state and recent service logs.
3. Check for a configuration error introduced by a recent change.
4. Check available storage and system resources.
5. Restart only the affected service when appropriate, then verify it recovers.

**Lesson:** Change one variable at a time and record what changed. Random restarts may restore service while hiding the cause.

### Logs Grow Faster Than Expected

**Check:**

- Which service is generating the volume?
- Is a client stuck in a retry loop?
- Is a rule firing repeatedly?
- Is the retention approach appropriate for a home lab?
- Is the 1 TB storage being consumed by logs rather than normal service data?

**Lesson:** Logging is a control and an operational liability. Retention, storage, and privacy have to be managed together.

## Lessons Learned

### 1. Detection Is Not Response

Suricata's role is to identify and record traffic that matches detection logic. In this lab, it does not block, isolate, or remediate. Keeping those functions separate prevents a common beginner mistake: describing an IDS as if it were a complete security solution.

### 2. Visibility Determines Detection Quality

A sensor can only evaluate traffic it sees. Sensor placement, interface selection, encrypted traffic, and alternate DNS paths all limit the evidence available. Good analysis starts by asking what the tool could not see.

### 3. DNS Is Both a Control Point and Sensitive Telemetry

AdGuard Home helps filter requests and provides useful logs, but those logs can reveal private behavior. Security monitoring has a privacy cost, so retention and publication require deliberate limits.

### 4. Context Prevents False Conclusions

A domain request or IDS alert rarely tells the whole story. Timing, device role, related traffic, and expected application behavior determine whether a signal is routine, suspicious, or inconclusive.

### 5. Documentation Is Part of the Control

Architecture notes, review logs, and troubleshooting procedures make the lab repeatable and explainable. Without documentation, the project would be only a set of installed tools. With documentation, it demonstrates analysis, decision-making, and operational discipline.

### 6. Start with Detection Before Enforcement

Detect-only operation creates room to learn normal patterns and evaluate alert quality before considering any enforcement design. It also reduces the risk of breaking the network based on untested assumptions.

### 7. Honest Limitations Build Credibility

The lab does not claim enterprise coverage, automated response, complete traffic visibility, or a mature recovery capability. Stating those limits clearly makes the implemented work more credible, not less.
