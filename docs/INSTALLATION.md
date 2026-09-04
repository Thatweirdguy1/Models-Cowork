# Installation

## Windows quick start

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -DryRun
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer copies only Model Cowork-owned paths and creates timestamped backups under `%USERPROFILE%\.model-cowork\backups` before replacing an existing installation. Start a **new** task/session in each host after installation.

## Installed locations

| Host | Location |
|---|---|
| Codex | `%USERPROFILE%\plugins\model-cowork` and the personal marketplace |
| Claude Code | `%USERPROFILE%\.claude\skills\model-cowork`, agents, command, editable source |
| GitHub Copilot | `%USERPROFILE%\.copilot\skills\model-cowork` and custom-agent profiles |
| Antigravity | `%USERPROFILE%\.gemini\config\plugins\model-cowork` |
| Ollama adapter | `%USERPROFILE%\.model-cowork\ollama` |
| Hermes Agent | `%LOCALAPPDATA%\hermes\skills\model-cowork` on the Windows desktop; `%USERPROFILE%\.hermes\skills\model-cowork` as the CLI fallback |

The installer reports hosts whose executable is not on `PATH`. Their files were installed, but you should open/restart the app and test an invocation.

## Ollama

Ollama is optional. When running, Model Cowork queries `http://127.0.0.1:11434/api/tags` to discover model names.

```powershell
python $env:USERPROFILE\.model-cowork\ollama\model_cowork.py discover-ollama
```

`local-private` excludes cloud-tagged models and returns no route rather than silently sending work to a cloud provider.

## Hermes Agent

Hermes discovers Model Cowork as a native skill and makes it available in new sessions. On Windows, the global installer detects the Hermes desktop data directory and copies it to `%LOCALAPPDATA%\hermes\skills\model-cowork`; if that directory is absent, it uses `%USERPROFILE%\.hermes\skills\model-cowork`. You can also install directly from GitHub as a tap:

```powershell
hermes skills tap add Thatweirdguy1/Models-Cowork
hermes skills install Thatweirdguy1/Models-Cowork/model-cowork
```

Start a new Hermes session, use `/reload-skills`, or install with Hermes' current-session refresh option. Model Cowork prefers the active Hermes model and recognizes NVIDIA Nemotron 3 Ultra aliases, including `nvidia/nemotron-3-ultra-550b-a55b` and the Nous Portal `nvidia/nemotron-3-ultra:free` variant. It never changes your provider, model selection, or credentials.

## Uninstall

```powershell
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1
```

Only Model Cowork-owned paths are removed. Marketplace history and backups remain intentionally recoverable.
