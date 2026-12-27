# Case study template: content operations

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

[Client, anonymised] is a [industry] organisation that publishes [content types]. An agent was introduced to help with [research / drafting / adaptation / scheduling].

[Outcome in one sentence, with a measured figure or the words "not measured".]

## Problem

### Business context

- [Content types, channels, and volume range]
- [Where the process slowed down]
- [How brand and factual checks were done]

### Technical context

- [Type of content system and publishing workflow]
- [Location and format of the brand guidelines]

## Constraints

| Constraint | Detail |
|---|---|
| Timeline | [Agreed period] |
| Team | [Roles involved] |
| Compliance | [Policies or regulations that applied] |
| Data location | [Where data had to stay] |

## Architecture

[Describe the path from brief to draft, review, approval, and publication.]

| Component | Role | Technology |
|---|---|---|
| Agent interface | [How operators used it] | [Technology] |
| Workflow automation | [Steps between brief and publication] | [Technology] |
| Content system | [Draft and publish access given] | [Technology] |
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
| A1 Read-only | [For example: read guidelines, research topics] | [Policy] |
| A2 Draft | [For example: draft articles and metadata] | [Reviewer role] |
| A3 Approval-gated | [For example: publish a page, send a newsletter] | [Approver role] |
| A4 Bounded automation | [Pre-approved recurring workflow, or "none"] | [Owner and scope] |

Controls to describe, if they were in place:

- A person approves everything before publication
- Facts, claims, and sources checked
- Rights to images and quoted text confirmed
- AI use disclosed where policy requires it

## Outcomes

Use measured values only. Write "not measured" where there is no baseline.

| Metric | Before | After | How it was measured |
|---|---|---|---|
| Time from brief to approved draft | [Value] | [Value] | [Source and period] |
| Editor changes per draft | [Value] | [Value] | [Source and period] |
| Corrections after publication | [Value] | [Value] | [Source and period] |
| Items published | [Value] | [Value] | [Source and period] |

**Feedback:** [Real, approved feedback, or remove this line.]

**Problems and limits:** [What did not work, and what the results do not show.]

## Lessons learned

Answer the questions that apply:

- Were the briefs clear enough?
- Which checks could not be automated?

- What worked and should be repeated?
- What would be done differently?
- Which parts can be reused, and which were specific to this client?
