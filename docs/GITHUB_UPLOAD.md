# GitHub Upload Guide

This project is ready to publish as a normal Python repository.

## 1. Verify Local State

```bash
source .venv/bin/activate
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 pytest -q
python -m compileall src/shortdrama_pipeline
```

Check that no secrets are staged:

```bash
rg -n "ARK_API_KEY|Bearer|api_key|secret|password|token" . -g '!/.venv/**' -g '!/outputs/**' -g '!/outputs_*/**'
```

Expected matches should only be code, tests, README, `.env.example`, or `SECURITY.md`.

## 2. Initialize Git

```bash
git init
git add .
git status --short
git commit -m "Initial shortdrama pipeline"
```

`git status --short` should not include `.env`, `.venv`, `outputs/`, or generated media.

## 3. Create GitHub Repository

If GitHub CLI is installed and authenticated:

```bash
gh repo create shortdrama-pipeline --private --source=. --remote=origin --push
```

Use `--public` instead of `--private` only if you are sure you want the project public.

If GitHub CLI is unavailable, create an empty repository on GitHub, then run:

```bash
git remote add origin git@github.com:<your-user-or-org>/shortdrama-pipeline.git
git branch -M main
git push -u origin main
```

## 4. After Upload

Keep real production configuration out of the repository. Each machine should create its own local `.env` from `.env.example`.

