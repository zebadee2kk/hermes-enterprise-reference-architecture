# Executive summary

## Problem statement

Organisations are adopting AI agents quickly, and governance often comes later. An agent with too much access can take destructive actions after a single prompt injection. Costs can grow without budget controls. Client data can leak into logs, memory, or external APIs. Without records, there is little evidence for an audit.

This reference architecture sets out the controls to plan for before an agent is given more access.

## Solution architecture

The Hermes Enterprise Reference Architecture describes a governed, observable agentic AI platform built around two core layers:

**Agent and orchestration layer** — the operator-facing control surface. It provides chat and task interaction, workflow routing, approval prompts, and run history. Model calls, tool calls, and memory writes should all be traced.

**Access and policy layer** — identity, roles, and tool policy. It defines who can do what, when, and under which approval model. Every mutating action should have an owner, a reason, and an audit record.

Together, these layers let agents read, reason, draft, and act while people stay in control of every change.

## Deployment models

The architecture can be placed on several kinds of host, chosen to match the client's infrastructure, risk appetite, and operational capacity.

| Model | Typical environment | Consider it when |
|---|---|---|
| **Hyper-V appliance** | Windows-hosted virtual machine on client premises | The client already runs Hyper-V |
| **VMware appliance** | vSphere/ESXi virtual machine | The client already runs VMware |
| **Proxmox appliance** | Open-source hypervisor on dedicated hardware | An open-source hypervisor is preferred |
| **Bare-metal appliance** | Dedicated mini-PC or server at client site | Dedicated hardware or an isolated site is needed |
| **Cloud or VPS** | Hosted virtual machine | Public webhooks or always-on integrations are needed |

All models use the same software stack and governance model. The host affects placement, sizing, and lifecycle management, not the policy model.

## Example appliance profiles

| Profile | What it does |
|---|---|
| **Read-only reconnaissance** | Analyses systems and produces documentation without changing anything |
| **Content operations** | Researches, drafts, and publishes content with approval gates |
| **Support desk co-pilot** | Triages tickets, suggests resolutions, and drafts replies |
| **Finance/admin automation** | Extracts data, flags anomalies, and prepares reconciliations |
| **Managed AI jump-box** | Provides a secure local management point for support operations |
| **Executive reporting** | Produces recurring management reports from operational data |

Each profile starts with limited access. See [client appliance profiles](client-appliance-profiles.md) for allowed, approval-gated, and blocked actions.

## What the pattern is designed to do

- **Make deployments repeatable** — shared blueprints and checklists replace one-off builds.
- **Limit the effect of mistakes** — deny-by-default tool access and approval gates sit between the agent and production systems.
- **Leave evidence** — traces and approval records support security review and incident review.
- **Allow reuse** — one architecture can serve several departments or use cases.

These are design aims, not measured results. Define success measures and record a baseline before a pilot, so that any benefit can be shown with real figures.

## What this is not

- It is not a single vendor product.
- It is not a fully autonomous or unsupervised system.
- It is not a replacement for upstream documentation from Hermes, LangGraph, n8n, LiteLLM, Mem0, Langfuse, or Promptfoo.
- It is not intended to expose private infrastructure, client data, or credentials.

## Getting started

1. **Read this summary and the architecture overview** — confirm the pattern fits your environment and risk model.
2. **Select a deployment model** — base the choice on your existing infrastructure.
3. **Start with a read-only pilot** — the agent can analyse, recommend, and draft, but cannot change production systems.
4. **Enable approval gates** — any mutation requires explicit human approval during the pilot.
5. **Verify observability** — confirm that model calls, tool calls, and memory writes are traced before expanding scope.
6. **Expand tool access gradually** — add mutating tools only after the baseline is stable and the approval model is proven.

Agree the pilot's scope, review date, and success criteria before it starts.

---

*This summary is written for directors and owners. For full detail, see the [architecture overview](architecture/overview.md) and [security and governance model](security-and-governance.md).*
