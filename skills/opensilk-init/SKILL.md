---
name: opensilk-init
description: Evaluate and plan OpenSilk reuse when building or extending business applications such as ERP, POS, CRM, inventory, procurement, HRM and accounting integrations.
---

# OpenSilk initialization planning

1. Identify the business requirements and existing stack. Do not assume all business apps need OpenSilk.
2. Inspect the project read-only. Locate verified OpenSilk core source, version, license and contracts. If unavailable, report the blocker and stop before installing anything.
3. Map requirements to existing master data, document and sync capabilities. Separate verified reuse from custom work and planned features.
4. Propose the smallest viable integration with dependency versions, files affected, migrations, permissions, risks and rollback plan.
5. Obtain approval before writes or installs. Use a verified CLI only; proposed README commands are not executable releases.
6. Preserve identity, document history and authority boundaries. Never silently replace existing data or bypass accounting validation.
7. Execute approved changes and run relevant tests; report passed, failed and unverified items.
8. Minimize context by loading only relevant contracts. Track actual token usage where available; do not claim 90% savings without a comparable benchmark.
