# Validation Report

Validated on Windows on 2026-09-04.

## Passed

- Nine dependency-free router tests: task scenarios, availability filtering, Ollama `:latest` aliases, local-private cloud exclusion, conflict rejection, ownership release, registry uniqueness, Nemotron 3 Ultra alias matching, and runtime-discovered Hermes models.
- Codex plugin validator passed for `1.1.0+codex.20260904075433`.
- All five formally validated copies of the Model Cowork skill passed the skill validator, including both the Hermes host pack and the repository-root Hermes tap skill.
- Every JSON manifest, schema, registry, and template parsed successfully.
- Six host ZIPs contain their native manifest/directory at archive root, including `SKILL.md` at the Hermes archive root.
- The secret scan found no high-confidence credential signatures.
- Global installer completed twice; the second run backed up all replaced Model Cowork targets.
- Codex reports `model-cowork@personal` installed and enabled.
- Claude Code skill, agents, command, and editable source are installed.
- Copilot skill and custom-agent profiles are installed.
- Antigravity native plugin is installed under its detected plugin directory.
- Ollama `/api/tags` discovery succeeded and local-private routing returned only local models.
- Hermes Agent v0.21.0 was detected in the Windows desktop runtime, and the Hermes skill was installed at `%LOCALAPPDATA%\hermes\skills\model-cowork` without changing provider or credential files.
- The personal Codex marketplace passes the official name helper and is encoded as UTF-8 without BOM.

## Verification boundaries

- Copilot, `agy`, Ollama, and Hermes were not available on `PATH`; Hermes was verified through its detected desktop executable, while the other listed hosts retain their earlier filesystem/runtime verification boundaries.
- No deployment, payment mutation, or destructive external action was performed.
- Start a new Codex/Claude/Copilot/Antigravity/Hermes task after installation so each host reloads its skills and agents.
