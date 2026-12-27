# Case study template: client appliance deployment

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

[Client, anonymised] is a [industry] organisation. A managed AI appliance was deployed at [type of location] to support [use case].

[Outcome in one sentence, with a measured figure or the words "not measured".]

## Problem

### Business context

- [What the client wanted to do and why an appliance was chosen]
- [Alternatives considered]

### Technical context

- [Existing hypervisor, network, and backup arrangements]
- [Identity provider and remote access method]
- [Systems to be connected]

## Constraints

| Constraint | Detail |
|---|---|
| Timeline | [Agreed period] |
| Team | [Roles involved] |
| Compliance | [Policies or regulations that applied] |
| Data location | [Where data had to stay] |
| Hosting | [Limits on hardware, hypervisor, or network] |

## Architecture

[Describe the appliance, its network placement, and the systems it could reach. Use a simplified diagram without real addresses or names.]

| Component | Role | Technology |
|---|---|---|
| Agent interface | [How operators used it] | [Technology] |
| Tool gateway | [Systems exposed and policy applied] | [Technology] |
| Memory | [What was stored and who could review it] | [Technology] |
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
| A1 Read-only | [For example: read approved sources] | [Policy] |
| A2 Draft | [For example: draft reports or tickets] | [Reviewer role] |
| A3 Approval-gated | [For example: update a connected system] | [Approver role] |
| A4 Bounded automation | [Pre-approved recurring workflow, or "none"] | [Owner and scope] |

Controls to describe, if they were in place:

- Dedicated network segment and outbound allow-list
- Secrets held in an approved store
- Named support accounts over an encrypted tunnel
- Backup, with a restore test

## Outcomes

Use measured values only. Write "not measured" where there is no baseline.

| Metric | Before | After | How it was measured |
|---|---|---|---|
| Time from approval to first use | [Value] | [Value] | [Source and period] |
| Restore test result | [Value] | [Value] | [Source and period] |
| Open findings at the security review | [Value] | [Value] | [Source and period] |
| Active users | [Value] | [Value] | [Source and period] |

**Feedback:** [Real, approved feedback, or remove this line.]

**Problems and limits:** [What did not work, and what the results do not show.]

## Lessons learned

Answer the questions that apply:

- Which site preparation took longer than planned?
- Was the sizing right?
- Did the restore test work the first time?

- What worked and should be repeated?
- What would be done differently?
- Which parts can be reused, and which were specific to this client?
