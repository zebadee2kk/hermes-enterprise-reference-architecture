# Case study template: infrastructure and managed jump-box

> **This is a template, not a real engagement.** Text in square brackets is a placeholder. Delete every guidance line before publication.

| Field | Value |
|---|---|
| Status | Draft |
| Author | [Author or team] |
| Date | [YYYY-MM-DD] |
| Version | [Version] |

## Before publication

- [ ] Every placeholder replaced or removed
- [ ] Client name and identifying details removed, or written client approval recorded
- [ ] Personal names, email addresses, and ticket numbers removed
- [ ] Internal addresses, hostnames, system names, and credentials removed
- [ ] Every figure has a recorded source and measurement period
- [ ] Every quote is real and approved by the person quoted
- [ ] Reviewed by the domain owner
- [ ] Approved for publication by [approver role] on [date]

See the [case study guide](README.md) for the full redaction rules.

## Summary

[Client, anonymised] is a [industry] organisation with a [size range] infrastructure. A managed AI jump-box was introduced to support [diagnostics / documentation / change preparation].

[Outcome in one sentence, with a measured figure or the words "not measured".]

## Problem

### Business context

- [Who managed the infrastructure and how]
- [Problems with access, records, or change control]

### Technical context

- [Types of systems managed, in general terms]
- [Existing monitoring and inventory]
- [Previous remote access method]

## Constraints

| Constraint | Detail |
|---|---|
| Timeline | [Agreed period] |
| Team | [Roles involved] |
| Compliance | [Policies or regulations that applied] |
| Data location | [Where data had to stay] |

## Architecture

[Describe how operators reach the jump-box, what it can read, and how a change is approved and carried out. Do not publish firewall rules, access paths, or defensive details.]

| Component | Role | Technology |
|---|---|---|
| Agent interface | [How operators used it] | [Technology] |
| Remote access | [Method, in general terms] | [Technology] |
| Inventory and monitoring | [Read-only sources used] | [Technology] |
| Model gateway | [Models used and where they ran] | [Technology] |
| Observability | [What was traced and for how long it was kept] | [Technology] |

- **Environment:** [On-premises / private cloud / hybrid]
- **Host:** [Hyper-V / VMware / Proxmox / bare metal / cloud VM]
- **Availability:** [Single node / standby / cluster]
- **Network:** [Placement and allowed traffic, described in general terms]

## Governance

Autonomy levels follow the [security and governance model](../../docs/security-and-governance.md).

| Level | Actions in this engagement | Approval |
|---|---|---|
| A1 Read-only | [For example: read logs and monitoring] | [Policy] |
| A2 Draft | [For example: draft runbook steps and change records] | [Reviewer role] |
| A3 Approval-gated | [For example: restart a service, change configuration] | [Approver role] |
| A4 Bounded automation | [Pre-approved recurring workflow, or "none"] | [Owner and scope] |

Controls to describe, if they were in place:

- Named accounts and session logging
- No direct inbound access from the internet
- A change window and rollback plan for each change
- Backup and restore of the jump-box itself

## Outcomes

Use measured values only. Write "not measured" where there is no baseline.

| Metric | Before | After | How it was measured |
|---|---|---|---|
| Time to diagnose | [Value] | [Value] | [Source and period] |
| Share of changes with a complete record | [Value] | [Value] | [Source and period] |
| Changes rolled back | [Value] | [Value] | [Source and period] |
| Access review findings | [Value] | [Value] | [Source and period] |

**Feedback:** [Real, approved feedback, or remove this line.]

**Problems and limits:** [What did not work, and what the results do not show.]

## Lessons learned

Answer the questions that apply:

- Were the existing runbooks good enough to use?
- What happens when the jump-box is not available?

- What worked and should be repeated?
- What would be done differently?
- Which parts can be reused, and which were specific to this client?
