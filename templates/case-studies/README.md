# Case study templates

Reusable templates for public case studies. They contain no real engagements, clients, figures, or quotes.

| Template | Use it for |
|---|---|
| [Agentic workflow](agentic-workflow.md) | A business process with agent decisions and approval points |
| [Client appliance deployment](client-appliance-deployment.md) | A managed appliance at a client site or in a private cloud |
| [Support desk co-pilot](support-desk-copilot.md) | Ticket triage, reply drafting, and knowledge articles |
| [Content operations](content-operations.md) | Research, drafting, review, and publication |
| [Infrastructure and managed jump-box](managed-jump-box.md) | Diagnostics, documentation, and controlled changes |

## How to use a template

1. Copy it to a private working location. Fill it in there, not in this public repository.
2. Replace each placeholder in square brackets, or remove the line.
3. Record the source of every figure. Write "not measured" where there is no baseline.
4. Complete the "Before publication" list. Leave a box empty until the check has been done.
5. Publish only after the named approver has agreed.

## Redaction rules

1. Do not publish a client name without written approval.
2. Remove details that identify a client together, such as industry, town, and size.
3. Remove personal names, email addresses, and ticket numbers. Quote a person only with their consent.
4. Remove internal addresses, hostnames, and URLs. Use the documentation ranges in [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) and `example.com` where an example is needed.
5. Remove keys, tokens, and credentials, also from screenshots and logs.
6. Remove security details such as firewall rules, access paths, and open findings.
7. Use ranges where an exact figure is commercially sensitive. Never estimate a result and present it as measured.
8. Remove prices and contract terms.

## Related documents

- [Security and governance model](../../docs/security-and-governance.md)
- [Client appliance profiles](../../docs/client-appliance-profiles.md)
- [Memory, observability and evaluation](../../docs/memory-observability-evals.md)
- [Client discovery checklist](../client-discovery-checklist.md)
- [Deployment checklist](../deployment-checklist.md)
