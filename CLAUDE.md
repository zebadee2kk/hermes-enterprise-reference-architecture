# CLAUDE.md

A reusable reference architecture for governed, Hermes-style AI agent platforms. It holds documents and templates only, and it is public.

## Where to look

- `docs/architecture/overview.md`: start here.
- `docs/security-and-governance.md`: required controls and the autonomy levels.
- `docs/deployment/`: blueprints for each platform.
- `templates/`: approval gate, client discovery and deployment checklists.

## Checks

There is no test suite or CI. Check that links and file paths work, and keep the README's reading order up to date.

## Do not

- Add client data, live configuration, internal addresses, logs, exports, keys or tokens. Keep examples generic.
- Weaken the default policy. New tools are denied until they have an owner, a purpose and a list of allowed operations.
- Describe an external change without an approval step.
- Tie the design to one vendor.
- Copy documentation from the upstream products. Link to it.
