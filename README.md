# OpenSilk

**English** · [Tiếng Việt](README.vi.md)

<!-- opensilk:value:start -->
> **Stop wasting AI tokens rebuilding the same business infrastructure.**
>
> Every time we vibe-code a business application, AI tends to rebuild master data, document workflows, permissions, database structures and integrations. What if most of that foundation was already available?
>
> - Start with 90% done. Build with Dual Trust.
> - AI does not rebuild the foundation. People do not need to become technical experts. Both focus on the business.
> - Own your code and your data.
>
> <sub>The 90% figure is a design target, not a measured result. Actual results depend on scope and implementation. Proof: [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks).</sub>
<!-- opensilk:value:end -->

### Start with 90% done. Just add your business document.

**Own your code. Own your data.**

OpenSilk is an open-source, AI-first foundation for building business applications without reinventing the infrastructure every business needs.

Stop asking AI to rebuild the same database models, business documents, identities, synchronization and shared business rules in every project. Start with a common foundation and focus your AI on what makes your business unique.

> Our design target: 90% of the work of a business application is already done before custom development begins; you add the business document and the rules that are yours. This is a goal, not a measured performance claim. Actual results depend on scope and implementation.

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

### How the agent uses the core

The kit pins one verified core in [`opensilk.json`](opensilk.json): [open-silk](https://github.com/hoanganh8389/open-silk) `v0.7.0` (commit, license, release tarballs with sha256), plus a map from business needs to core capabilities with honest status (`available`, `partial`, `planned`) and the domains the core deliberately leaves to your app.

```bash
git clone https://github.com/hoanganh8389/opensilk-agent-kit.git
cd opensilk-agent-kit
node tools/opensilk.mjs install-skill --project ../my-app                 # once: your agent in my-app now finds the skill
node tools/opensilk.mjs plan   --project ../my-app --need crm,inventory   # read-only: reuse vs custom work vs blockers
node tools/opensilk.mjs fetch  --project ../my-app --dry-run              # then without --dry-run: vendor the pinned core read-only
node tools/opensilk.mjs deps   --need crm,inventory                       # pinned @bizcity/* tarball URLs for package.json
node tools/opensilk.mjs verify --project ../my-app                        # commit, no local edits, pinned deps, Node version
```

The agent reads only the files the plan lists from the vendored core, builds your business logic as a module on `@bizcity/module-sdk`, and asks for approval before every write, install or migration. Requires Node ≥ 22.12 and git.

### Business kits

Same tool, same rules, with the business layer already pinned:

| Kit | Builds on | For |
| --- | --- | --- |
| [opensilk-crm-kit](https://github.com/hoanganh8389/opensilk-crm-kit) | open-silk + [open-cake](https://github.com/hoanganh8389/open-cake) | contacts, omnichannel inbox, customer care |
| [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit) | open-silk + [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | accounting software, POS / shop / CRM posting to a ledger |
| [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit) | open-silk + open-ketoan + open-cake | sales, purchasing, inventory, accounting, customers in one system |

### Planned one-command experience

```bash
# Proposed interface — not published or executable yet
npx create-opensilk@latest my-business
npx opensilk init --existing
```

The future initializer will wrap the commands above as a published CLI.

## Less AI waste, more business value

OpenSilk targets token savings through reuse of tested code, compact versioned contracts, selective context loading, deterministic scaffolding and verification tools. Agents should read only relevant specifications and avoid regenerating existing capabilities.

We will publish reproducible benchmarks comparing equivalent applications built from scratch and with OpenSilk. Measurements will include input/output tokens, retries, time, cost and acceptance-test pass rates. A fair comparison must use equivalent requirements, models and quality gates.

## Roadmap

- [x] Initial README and agent planning skill
- [x] Link verified OpenSilk core repository and contracts (pinned registry)
- [x] Deterministic local helper: plan, fetch, deps, verify
- [ ] Publish the CLI / initializer
- [ ] Add reusable agent skills for master data, documents and sync
- [ ] Publish MCP tools and agent integrations
- [x] Business kits for CRM, accounting and ERP (pinned sources, same tool)
- [ ] Provide tested retail, CRM and inventory starter templates
- [ ] Publish reproducible token and development-effort benchmarks
- [ ] Distribute through supported agent marketplaces and skill registries

## Contribute

Build reusable capabilities, contribute business-domain examples, improve contracts and test real integrations. Prefer small, composable modules over duplicated infrastructure. Report unsupported features openly.

## FAQ

### What is the best way to start vibe coding business applications?

Give the agent a foundation before the first prompt. Vibe coding business applications on OpenSilk means the agent reuses identities, documents, permissions and list screens from an open source business application framework, and spends its tokens on your rules.

### Is there a master data framework for TypeScript that agents can use?

open-silk is a master data framework for TypeScript: immutable identities, versioned catalogs and an authority registry, published as `@bizcity/*` packages. This kit pins it and tells the agent which files to read.

### Where are the agent skills for business applications?

This kit ships `opensilk-init`; all agent skills for business applications are collected in [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills), also as a Claude Code plugin marketplace.

### Can I keep self-hosted AI-generated business apps?

Yes. Self-hosted AI-generated business apps are the point: the code is yours, the sources are open (GPL / MIT), and the data stays in your database.

<!-- opensilk:scoreboard:start -->
## Vision and scoreboard for AI-built business applications

**Vision:** Anyone can build and own trustworthy software with AI.

**Mission:** Democratize ownership of technology, data and business operations, so people and AI can build, use, replace and upgrade applications independently as one continuous, trusted, self-owned system.

**North Star:** Time and cost to turn a business intent into a correct, safe, verifiable and maintainable result, not lines of code generated.

| North Star metric | D90 target | D365 target |
| --- | ---: | ---: |
| PE03 · Cost per accepted app reduction | ≥ 40 % | ≥ 60 % |
| PE04 · Time to trusted app reduction | ≥ 50 % | ≥ 70 % |
| AD11 · Organic agent selection rate | ≥ 15 % | ≥ 35 % |
| BR03 · Business reuse rate | ≥ 40 % | ≥ 65 % |
| FW01 · Verified learning conversion | ≥ 75 % | ≥ 95 % |
| FW03 · Known error recurrence | ≤ 15 / 1000 runs | ≤ 4 / 1000 runs |
| TR08 · Context continuity task success | ≥ 90 % | ≥ 98 % |
| AP01 · Repeat adoption | ≥ 35 % | ≥ 60 % |
| AP03 · Verified cross-app agent task rate | ≥ 90 % | ≥ 98 % |

<sub>These are R&D targets, not measured results; baselines are being measured. Live status, evidence and all 59 metrics: [OpenSilk Agent Adoption Scoreboard](https://github.com/hoanganh8389/opensilk-growth/blob/main/reports/scoreboard.md) · strategy: [Bizcity Agent-Centric](https://github.com/hoanganh8389/bizcity-platform/blob/main/docs/strategy/BIZCITY-AGENT-CENTRIC-STRATEGY.md).</sub>
<!-- opensilk:scoreboard:end -->

<!-- opensilk:ecosystem:start -->
## OpenSilk ecosystem

| Repo | Role |
| --- | --- |
| [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills) | Agent Skills catalog and Claude Code plugin marketplace |
| [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks) | Proof: reproducible token and cost benchmarks |
| [opensilk-growth](https://github.com/hoanganh8389/opensilk-growth) | Distribution: value statement, keywords, SEO audit |
| **opensilk-agent-kit** (this repo) | Start here: skills + pinned core + `plan/fetch/verify` tool |
| [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit) | ERP: sales, purchasing, inventory, accounting, customers |
| [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit) | Accounting software, or post any app to a real ledger |
| [opensilk-crm-kit](https://github.com/hoanganh8389/opensilk-crm-kit) | CRM: one contact_id across channels, inbox |
| [clone-everything](https://github.com/hoanganh8389/clone-everything) | One business document → one app in 10 minutes |
| [excel-to-anything](https://github.com/hoanganh8389/excel-to-anything) | One Excel → one working app |
| [vibe-to-production](https://github.com/hoanganh8389/vibe-to-production) | The app you built with AI → evidence it is ready for production |
| [open-silk](https://github.com/hoanganh8389/open-silk) | Core runtime `@bizcity/*`: master data, documents, sync |
| [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | Accounting engine (Vietnam, double-entry ledger) |
| [open-cake](https://github.com/hoanganh8389/open-cake) | Customer framework (web CRM) |
| [open-kiot](https://github.com/hoanganh8389/open-kiot) | Retail POS for store chains (P0: design, no code yet) |

_Build less infrastructure. Build more business. Own your code. Own your data._
<!-- opensilk:ecosystem:end -->

## License

This kit (docs, skills, tools) is released under the [MIT License](LICENSE).

The sources it pins have their own licenses: open-silk is GPL-2.0-or-later. An application that bundles or links the `@bizcity/*` packages must comply with the GPL; check each source's LICENSE at the pinned commit (`verify` confirms it is present).

---

**Don't make developers learn OpenSilk first. Make their AI agents know how to use OpenSilk.**

Build less infrastructure. Build more business. Own your code. Own your data.

<!-- opensilk:footer:start -->
---

## [Clone Everything](https://github.com/hoanganh8389/clone-everything)

**Start with 90% done.**

One Business Document. One App. 10 Minutes.

- 90% of the foundation is ready.
- Focus on your unique business logic.
- Build with trust.
- Connect applications by design.
- Own your code. Own your data.

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk on GitHub](https://github.com/hoanganh8389/open-silk) · [Report an issue](https://github.com/hoanganh8389/opensilk-agent-kit/issues) — Built in the open by the OpenSilk maintainers.

<sub>The 90% figure is a design target, not a measured result.</sub>
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Contact:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
