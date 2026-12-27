# Case study template: support desk co-pilot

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

[Client, anonymised] is a [industry] organisation with a support team of [size range]. A co-pilot was introduced to help with [triage / drafting / knowledge articles].

[Outcome in one sentence, with a measured figure or the words "not measured".]

## Problem

### Business context

- [Ticket volume range and main ticket types]
- [Where time was lost]
- [Condition of the knowledge base]

### Technical context

- [Type of ticketing system and knowledge base]
- [Personal data in tickets and how it had to be handled]

## Constraints

| Constraint | Detail |
|---|---|
| Timeline | [Agreed period] |
| Team | [Roles involved] |
| Compliance | [Policies or regulations that applied] |
| Data location | [Where data had to stay] |

## Architecture

[Describe how a ticket reaches the co-pilot, what it suggests, and how a person reviews the reply.]

| Component | Role | Technology |
|---|---|---|
| Agent interface | [How operators used it] | [Technology] |
| Ticket integration | [Read and draft access given] | [Technology] |
| Knowledge retrieval | [Sources indexed and refresh method] | [Technology] |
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
| A1 Read-only | [For example: summarise tickets, find similar cases] | [Policy] |
| A2 Draft | [For example: draft replies and articles] | [Reviewer role] |
| A3 Approval-gated | [For example: send a reply, close a ticket] | [Approver role] |
| A4 Bounded automation | [Pre-approved recurring workflow, or "none"] | [Owner and scope] |

Controls to describe, if they were in place:

- A person reviews every customer-facing reply
- Personal data removed or limited before model calls
- Rejected suggestions recorded with a reason

## Outcomes

Use measured values only. Write "not measured" where there is no baseline.

| Metric | Before | After | How it was measured |
|---|---|---|---|
| First-response time | [Value] | [Value] | [Source and period] |
| Resolution time | [Value] | [Value] | [Source and period] |
| Share of suggestions accepted | [Value] | [Value] | [Source and period] |
| Reopened tickets | [Value] | [Value] | [Source and period] |

**Feedback:** [Real, approved feedback, or remove this line.]

**Problems and limits:** [What did not work, and what the results do not show.]

## Lessons learned

Answer the questions that apply:

- Did knowledge base quality limit the suggestions?
- Which ticket types should the co-pilot not handle?

- What worked and should be repeated?
- What would be done differently?
- Which parts can be reused, and which were specific to this client?
