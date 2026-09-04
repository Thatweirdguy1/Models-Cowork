---
name: model-cowork
description: Route, divide, delegate, hand off, review, and integrate software work across specialist models in Hermes Agent and other coding hosts.
---

# Model Cowork for Hermes Agent

Coordinate only when delegation reduces work. Keep one owner for small or tightly coupled changes.

## Hermes-native workflow

1. Inspect the repository, instructions, current changes, active Hermes model, and available tools before assigning work.
2. Classify work as architecture, frontend-ui, ux-accessibility, backend-api, database, payments-security, testing, git-github, documentation, language-stack, or mechanical.
3. Use `balanced` unless the user requests `quality`, `economy`, or `local-private`.
4. Record every assignment and its exact owned files in `.model-cowork/ledger.json`. Reject overlapping active ownership.
5. Use Hermes subagents for independent assignments. Give each worker only its objective, files, constraints, interface contracts, relevant context, verification requirements, and expected return artifact.
6. If a requested model or host is unavailable, keep the task on the active Hermes model or create a portable handoff from `templates/HANDOFF.md`; never claim delegation happened when it did not.
7. Require changed files, rationale, exact checks and results, and unresolved risks from each worker.
8. Let one lead integrate in ledger order, inspect every diff, resolve conflicts, and run final checks.
9. Only the integrator may commit or push. Deployment, payment changes, secrets, destructive operations, and remote mutations require explicit user approval.

## Model routing

Use the active Hermes model as lead by default. Do not modify Hermes provider settings, model configuration, or `~/.hermes/.env`.

NVIDIA Nemotron 3 Ultra is the preferred high-reasoning lead for architecture, long-running coding, difficult debugging, security review, and final integration. Recognized aliases include:

- `nvidia/nemotron-3-ultra-550b-a55b`
- `nvidia/nemotron-3-ultra:free`
- `nvidia-nemotron-3-ultra`
- `nemotron-3-ultra`

Before using model-specific delegation, inspect the models Hermes currently exposes. The registry is a seed and alias map, not a promise of entitlement. Unknown runtime-discovered Hermes models remain eligible, but do not invent capabilities for them. Prefer:

- strong reasoning models for architecture, security, payments, hard debugging, and final review;
- coding models for implementation and repository exploration;
- fast models for search, formatting, documentation, and bounded mechanical edits;
- vision-capable models for screenshots and UI comparison;
- local models only in `local-private` mode, failing closed when none are available.

When Python is available, preview routes with:

```text
python model-cowork/model_cowork.py route architecture --host hermes --mode quality --available nvidia/nemotron-3-ultra-550b-a55b
```

## Context and token discipline

- Reference files instead of pasting entire repositories.
- Give subagents only assignment-relevant context.
- Use deterministic search, parsers, formatters, and tests before additional model calls.
- Stop delegating when coordination costs more than the remaining work.
- Never hide failed or skipped verification to save tokens.

## Completion gate

Before completion, confirm there are no active ownership conflicts, inspect returned diffs, run checks proportional to risk, record skipped checks and reasons, and confirm that no unauthorized external action occurred. Return a readable summary plus a valid handoff packet when work must continue elsewhere.
