# Security

This project calls online generation APIs and may handle paid API credentials.

## Secrets

Do not commit real credentials. Keep local keys in `.env`, which is ignored by git.

Required production secret:

```env
ARK_API_KEY=...
```

If a key is accidentally pasted into chat, logs, commits, or issues, rotate it in the Volcengine Ark console before continuing.

## Generated Artifacts

Generated scripts, images, videos, SQLite databases, and model logs are runtime artifacts. They should stay under `outputs/` or `outputs_*`, which are ignored by git.

Before publishing a repository, run:

```bash
rg -n "ARK_API_KEY|Bearer|api_key|secret|password|token" . -g '!/.venv/**' -g '!/outputs/**' -g '!/outputs_*/**'
```

