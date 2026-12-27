# Managed AI appliance — service description

## Purpose

This document describes a **managed AI appliance** service based on this reference architecture: a governed AI platform deployed and operated on infrastructure the client controls. It supports discovery calls, proposals, and scoping conversations.

> **Scope:** This is a general description, not an offer or a contract. Scope, commercial terms, and support terms are agreed per contract.

---

## What the managed AI appliance is

The appliance is a set of standard components for agent interaction, workflow automation, model access, memory, and observability. It runs as a virtual machine or on dedicated hardware at a location the client approves.

The managed service can cover deployment, configuration, monitoring, updates, policy maintenance, and support. The contract states which of these are included.

---

## Who it is for

| Audience | What they usually need |
|---|---|
| **Technology leaders** | A controlled way to test and adopt AI agents |
| **IT operations** | A documented deployment with an agreed update and support model |
| **Security and governance teams** | Approval gates, audit records, and clear data boundaries |
| **Business teams** | Help with defined workflows such as support, content, or reporting |

---

## What problems it addresses

1. **Fragmented AI tools** — teams adopt separate tools without shared controls.
2. **Security and compliance risk** — AI use that is not approved can bypass data-handling policies.
3. **Operational effort** — internal teams may not have time to deploy and maintain AI infrastructure.
4. **Unclear governance** — no agreed model for what AI may do, which data it may read, and who is accountable.
5. **Pilots that stop** — a proof of concept is hard to move to production when controls were not part of the design.

---

## Deployment options

| Option | Consider it when | Reference |
|---|---|---|
| **Hyper-V** | The client already uses Microsoft virtualisation | [Hyper-V blueprint](../deployment/hyperv-blueprint.md) |
| **VMware vSphere / ESXi** | The client already runs a VMware estate | [VMware blueprint](../deployment/vmware-blueprint.md) |
| **Proxmox VE** | An open-source hypervisor is preferred | [Proxmox blueprint](../deployment/proxmox-blueprint.md) |
| **Bare metal** | Dedicated hardware, a local GPU, or an isolated site is needed | [Linux baseline](../deployment/linux-vm-baseline.md) |
| **Cloud or VPS** | Public webhooks or hosted integrations are needed | [Deployment patterns](../deployment-patterns.md) |

Supported versions, hardware, and network design are confirmed during discovery.

---

## Software components

| Component | Role |
|---|---|
| **Hermes** or an equivalent agent interface | Operator interaction, tool use, and approval prompts |
| **LangGraph** | Workflow routing and control |
| **n8n** | Scheduled and event-driven integrations |
| **LiteLLM** | Model routing, usage capture, and budget control |
| **Local model server** (optional, for example LM Studio or Ollama) | Runs open-weight models on client hardware |
| **Mem0 and Qdrant** | Reviewable long-term memory and semantic search |
| **Tool Proxy** or a governed MCP gateway | Tool policy, approval, and audit |
| **Langfuse** | Traces, cost reporting, and evaluation scores |

The exact set depends on the use case. A small pilot may need fewer components.

**Data location:** with local models only, prompts can stay on the appliance. If a cloud model or an external integration is enabled, the data sent to it leaves the client's environment. The client approves each such route before it is used.

---

## Appliance profiles

### By use case

The [client appliance profiles](../client-appliance-profiles.md) define the starting permissions for each use case:

- read-only reconnaissance;
- content operations;
- support desk co-pilot;
- finance and admin automation;
- managed AI jump-box;
- executive and management reporting.

### By size

| Size | Typical purpose | Availability options |
|---|---|---|
| **Starter** | Pilot, proof of concept, or test | Single node |
| **Standard** | One team in production | Single node, or a warm standby if agreed |
| **Enterprise** | Several teams in production | Redundancy designed and tested per contract |

CPU, memory, storage, and GPU are sized in discovery from the chosen models, the expected use, and the retention period. The [deployment blueprints](../deployment/hyperv-blueprint.md) give starting points for a virtual machine without local model serving. User numbers are confirmed by testing, not promised in advance.

---

## Governance and approval model

### Autonomy levels

| Level | Name | Description | Examples |
|---|---|---|---|
| **A0** | Advice only | Agent can analyse and recommend, but cannot call tools | Architecture advice, draft plans |
| **A1** | Read-only tools | Agent can read approved sources | Read an issue, query documentation |
| **A2** | Draft mutations | Agent can prepare changes but not apply them | Draft an email or configuration |
| **A3** | Approval-gated mutation | Agent can apply changes after explicit approval | Create a ticket, trigger a workflow |
| **A4** | Bounded automation | Agent can run pre-approved recurring workflows within strict scope | Weekly report, memory hygiene |

The [security and governance model](../security-and-governance.md) also defines A5, high autonomy. It is not part of this service.

**Default policy:** deny by default. A new tool, workflow, or memory sink is not available to the agent until it has a named owner, a purpose, allowed and blocked operations, approval requirements, audit output, and rollback guidance.

### Who approves what

| Action | Usual approver |
|---|---|
| Read approved sources | Covered by the agreed policy |
| Write to an internal system | A named approver |
| Send data or messages outside the organisation | A named approver; a second approver for high-risk actions |

### Operations blocked by default

These are blocked unless the client has approved a specific exception:

- deleting repositories, projects, production data, or backups;
- force-pushing or rewriting shared history;
- extracting broad secrets or credential stores;
- sending external communications without approval;
- publishing website or social content without approval;
- changing firewall, VPN, identity, or production access controls without approval;
- running arbitrary shell commands on production systems.

### Audit and compliance

- Model calls, tool calls, and approvals are recorded for review. The client agrees what content is stored and for how long.
- Approval records can be exported. If records must be tamper-resistant, a separate write-once store is added to the design.
- System prompts and policies are kept under version control.
- The service can supply evidence for a compliance review. It does not make an organisation compliant by itself.

---

## Delivery approach

Each phase ends with a review. The next phase starts only when its entry conditions are met. Durations are agreed in the project plan.

### Phase 1 — Discovery and scoping

- Agree the use case, success measures, and a baseline.
- Review the hypervisor, network, storage, identity, and backup arrangements.
- Record data-handling, security, and approval requirements.
- Choose the profile and size, and agree the scope and support terms.

### Phase 2 — Provisioning

- Build and harden the appliance.
- Configure the network segment and firewall rules.
- Deploy the components and connect the identity source.
- Set up backup, and complete a restore test.

### Phase 3 — Pilot

- Start at A1, read-only, with a small group of users.
- Confirm that traces and approval records are complete.
- Run the baseline evaluations.
- Add draft actions (A2) after the first governance review.

### Phase 4 — Production

- Enable approval-gated actions (A3) one system at a time.
- Extend access to more users in steps.
- Hand over documentation and runbooks.

### Phase 5 — Operation

- Apply updates in agreed maintenance windows, with a rollback plan.
- Review policies, access, cost, and evaluation results at agreed intervals.
- Review sizing and the architecture when use changes.

A client can stop after any phase. The exit plan covers data export, removal of access, and secure deletion.

---

## Support model

**Support terms are agreed per contract.** This includes support hours, contact channels, targets, escalation, and maintenance windows. This document makes no commitment on any of them.

### What the managed service can include

- **Deployment and configuration** — setup, network integration, and model selection.
- **Monitoring** — health checks, resource use, and error detection.
- **Updates** — operating system, component, and model updates after testing.
- **Backup and recovery** — configuration, workflow definitions, memory, and traces, with restore tests.
- **Governance reviews** — approval policies, access, and audit records.

### What needs a separate agreement

- model training or fine-tuning;
- integration with bespoke systems;
- on-site installation and hardware supply;
- formal certification work.

### Client responsibilities

- Name an owner for the service and an approver for each type of action.
- Provide the agreed infrastructure, access, and test data.
- Decide which data the agent may use.
- Report changes that affect the appliance, such as network or identity changes.

---

## What is not included

1. **Unsupervised autonomy** — high-impact actions need human approval.
2. **Public-facing chatbots** — the service is for internal use. Customer-facing use needs its own assessment.
3. **Guaranteed accuracy** — AI output can be wrong. People must review output that matters.
4. **Guaranteed results** — savings and other benefits depend on the use case and must be measured.
5. **Every integration** — each integration is scoped, reviewed, and approved separately.
6. **Legal or compliance advice** — data processing terms must be agreed in the contract before personal data is used.
7. **Pricing** — this document contains no prices.

---

## Related documents

- [Executive summary](../executive-summary.md)
- [Architecture overview](../architecture/overview.md)
- [Security and governance model](../security-and-governance.md)
- [Backup and restore pattern](../deployment/backup-restore-pattern.md)
- [Remote support access pattern](../deployment/remote-support-access-pattern.md)
- [Client discovery checklist](../../templates/client-discovery-checklist.md)
