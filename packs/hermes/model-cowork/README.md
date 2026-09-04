# Model Cowork for Hermes Agent

This is the Hermes-native skill pack for Model Cowork. It uses Hermes' active model as the lead, supports safe subagent delegation, recognizes NVIDIA Nemotron 3 Ultra as a preferred reasoning model, and preserves runtime-discovered models as availability changes.

Install from the repository tap:

```text
hermes skills tap add Thatweirdguy1/Models-Cowork
hermes skills install Thatweirdguy1/Models-Cowork/model-cowork
```

Or copy this directory to `%LOCALAPPDATA%\hermes\skills\model-cowork` for the Windows desktop, or `~/.hermes/skills/model-cowork` for a CLI-style installation. Start a new session or run `/reload-skills` afterward.

No API keys, provider settings, or credentials are included or modified.
