# Examples

Real requests and the commands an agent runs for them with the OpenSilk Agent Kit. Run from the kit folder; `../my-app` is your project.

## POS for a coffee chain

```bash
node tools/opensilk.mjs install-skill --project ../my-app
node tools/opensilk.mjs plan --project ../my-app --need pos,inventory
```

Then in `my-app`:

```text
Build a POS for our 3 coffee shops with the opensilk-init skill: menu items with sizes, stock of ingredients per shop, end-of-day report. Plan first, reuse what the core pins, ask before installing anything.
```

## Internal purchase requests

```bash
node tools/opensilk.mjs install-skill --project ../my-app
node tools/opensilk.mjs plan --project ../my-app --need procurement,internal-tool
```

Then in `my-app`:

```text
Use the opensilk-init skill to build a purchase-request app: staff request, manager approves, purchasing orders. Reuse core documents and permissions instead of new tables.
```

## Add a module to an existing Node app

```bash
node tools/opensilk.mjs install-skill --project ../my-app
node tools/opensilk.mjs plan --project ../my-app --need internal-tool
```

Then in `my-app`:

```text
Inspect this project read-only, then use the opensilk-init skill to tell me which parts could reuse OpenSilk identities and documents. Do not change anything yet.
```

## What to expect

1. A plan: what is reused (with status), what is not available yet, what will be written for you, blockers.
2. A request for approval before `fetch`, dependency installs or any change.
3. Only the files the plan lists are read from the vendored sources.
4. `verify` and your tests at the end.
