# Case study template: agentic workflow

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

[Client, anonymised] is a [industry] organisation that ran [business process] through manual steps. An agentic workflow was introduced to [purpose].

[Outcome in one sentence, with a measured figure or the words "not measured".]

## Problem

### Business context

- [Which process, how many handoffs, and between which teams]
- [Where delays or errors occurred]
- [Why the process had to change]

### Technical context

- [Systems involved and how they exchanged data]
- [Audit requirements for the process]

## Constraints

| Constraint | Detail |
|---|---|
| Timeline | [Agreed period] |
| Team | [Roles involved] |
| Compliance | [Policies or regulations that applied] |
| Data location | [Where data had to stay] |

## Architecture

[Describe the workflow step by step: trigger, agent decisions, tool calls, approval points, and exceptions.]

| Component | Role | Technology |
|---|---|---|
| Agent interface | [How operators used it] | [Technology] |
| Orchestration | [How steps and exceptions were routed] | [Technology] |
| Workflow automation | [Systems connected] | [Technology] |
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
| A1 Read-only | [For example: read records, classify inputs] | [Policy] |
| A2 Draft | [For example: prepare updates, flag exceptions] | [Reviewer role] |
| A3 Approval-gated | [For example: write to a business system] | [Approver role] |
| A4 Bounded automation | [Pre-approved recurring workflow, or "none"] | [Owner and scope] |

Controls to describe, if they were in place:

- Least-privilege access for each connected system
- A trace for every workflow run
- A route to a person for exceptions
- A way to stop the workflow and undo a change

## Outcomes

Use measured values only. Write "not measured" where there is no baseline.

| Metric | Before | After | How it was measured |
|---|---|---|---|
| Process cycle time | [Value] | [Value] | [Source and period] |
| Error rate | [Value] | [Value] | [Source and period] |
| Staff time on the process | [Value] | [Value] | [Source and period] |
| Runs sent to a person | [Value] | [Value] | [Source and period] |

**Feedback:** [Real, approved feedback, or remove this line.]

**Problems and limits:** [What did not work, and what the results do not show.]

## Lessons learned

Answer the questions that apply:

- Was the first workflow small enough to verify?
- Which exceptions were not expected?

- What worked and should be repeated?
- What would be done differently?
- Which parts can be reused, and which were specific to this client?
