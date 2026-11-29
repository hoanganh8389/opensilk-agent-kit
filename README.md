# OpenSilk

### Build business apps. Start 90% done.

**Build 10× faster. Aim to use 90% fewer AI tokens. Own your code. Own your data.**

OpenSilk is an open-source, AI-first foundation for building business applications without reinventing the infrastructure every business needs.

Stop asking AI to rebuild the same database models, business documents, identities, synchronization and shared business rules in every project. Start with a common foundation and focus your AI on what makes your business unique.

> Our design target: have 90% of common business application foundations ready before custom development begins, and reduce AI token consumption by up to 90% in comparable development workflows. These are goals, not measured performance claims. Actual results depend on scope and implementation.

## Why OpenSilk?

Vibe coding makes software easy to create. It does not automatically make business data consistent, traceable or reliable.

Every new application can introduce another customer ID, product catalog, document model and integration. More applications should not mean more fragmented data.

OpenSilk aims to provide reusable infrastructure and contracts so your agents build business capabilities rather than repeatedly generating plumbing.

| Without a shared foundation | With OpenSilk (target experience) |
| --- | --- |
| Rebuild master data in every app | Reuse common identities and catalogs |
| Invent document tables and workflows | Reuse document lifecycle and contracts |
| Write one-off integrations | Reuse synchronization protocols |
| Repeatedly explain architecture to AI | Reuse concise agent skills and specs |
| Spend tokens debugging duplicated infrastructure | Spend tokens on unique business requirements |

## The foundation

- **Master Data Framework:** common catalogs, immutable identities, versioning and authority registry.
- **Document Framework:** document lifecycle, versions and links for end-to-end traceability.
- **Sync Framework:** discovery, snapshots, changefeeds, push/pull, conflict resolution and reconciliation.

These are target capabilities. Consult the actual core repository and its versioned contracts before relying on any implementation.

## Build what your business needs

POS, retail chains, CRM, inventory, procurement, accounting integrations, HRM, manufacturing and custom internal tools. Use only the capabilities you need. Existing systems should be able to integrate without a mandatory rewrite.

Accounting integrations must preserve the authority of the accounting ledger; operational documents and synchronization are not substitutes for posting or compliance validation.

## AI-first by design

OpenSilk Agent Kit is intended to help Claude Code, Cursor, Codex, Gemini CLI and other compatible agents discover, evaluate, initialize and extend OpenSilk.

### Try this prompt with your coding agent today

```text
Read README.md, AGENTS.md and skills/opensilk-init/SKILL.md.
I want to build a business application using OpenSilk where appropriate.
Inspect the existing project and verified OpenSilk core contracts.
Identify reusable capabilities before generating new code.
Propose a minimal integration plan and ask for approval before changes.
Do not invent packages, APIs or commands. Verify the integration with tests.
```

### Planned one-command experience

```bash
# Proposed interface — not published or executable yet
npx create-opensilk@latest my-business
npx opensilk init --existing
```

The future initializer should support machine-readable plans, dry runs, pinned versions, idempotent initialization and verification. Until a verified core URL and CLI release are configured, use the planning skill only.

## Less AI waste, more business value

OpenSilk targets token savings through reuse of tested code, compact versioned contracts, selective context loading, deterministic scaffolding and verification tools. Agents should read only relevant specifications and avoid regenerating existing capabilities.

We will publish reproducible benchmarks comparing equivalent applications built from scratch and with OpenSilk. Measurements will include input/output tokens, retries, time, cost and acceptance-test pass rates. A fair comparison must use equivalent requirements, models and quality gates.

## Roadmap

- [x] Initial README and agent planning skill
- [ ] Link verified OpenSilk core repository and contracts
- [ ] Build and publish deterministic CLI / initializer
- [ ] Add reusable agent skills for master data, documents and sync
- [ ] Publish MCP tools and agent integrations
- [ ] Provide tested retail, CRM and inventory starter templates
- [ ] Publish reproducible token and development-effort benchmarks
- [ ] Distribute through supported agent marketplaces and skill registries

## Contribute

Build reusable capabilities, contribute business-domain examples, improve contracts and test real integrations. Prefer small, composable modules over duplicated infrastructure. Report unsupported features openly.

## License

License selection is pending maintainer approval. No open-source license grant is implied by this draft; add an approved LICENSE before public release.

---

**Don't make developers learn OpenSilk first. Make their AI agents know how to use OpenSilk.**

Build less infrastructure. Build more business. Own your code. Own your data.
