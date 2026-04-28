# Shortdrama Pipeline

[中文](README.md) | English

A lightweight backend-first pipeline for generating Chinese short dramas. Give it a theme, target duration, and episode count; it generates a Chinese script, character reference images, shot videos, and final composed episode videos.

This is not a heavy production platform. It is designed as a practical backend workflow for creators, operators, and engineers who want to validate an AI short-drama production chain before building a full UI around it.

## What It Does

- Generates Chinese short-drama scripts with Seed 2.0.
- Keeps human review gates for scripts and character images.
- Generates one reference image per main character with Seedream.
- Preserves character consistency by passing approved reference image URLs into Seedance.
- Generates shot-level videos with Seedance 2.0 and composes final episodes with ffmpeg.
- Continues an existing project by reusing approved scripts and character references.
- Runs locally in fake mode without an API key, so you can test the full state machine first.

## Who It Is For

- Developers exploring AI-powered short-drama pipelines.
- Content teams testing Chinese drama ideas, hooks, and character setups.
- Engineering teams integrating Seed, Seedream, and Seedance into a stable backend workflow.
- Product teams that want a CLI/API-first prototype before building a web interface.

## Workflow

```text
enter topic, duration, episode count
  -> generate Chinese script with Seed 2.0
  -> run script quality checks
  -> wait for script review
  -> approve script
  -> generate character images with Seedream
  -> wait for character review
  -> approve characters
  -> generate shot videos with Seedance 2.0
  -> compose final episode videos with ffmpeg
  -> completed
```

The two review gates are intentional. Short-drama quality depends heavily on script structure and recognizable characters, so the pipeline waits for approval before moving to the next expensive stage.

## Quick Start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
shortdrama --help
```

You can run the workflow without an Ark API key. In that case, the project automatically uses fake providers:

```bash
shortdrama create
shortdrama review <job_id>
shortdrama approve-script <job_id>
shortdrama approve-characters <job_id>
shortdrama project-latest <project_id>
```

Fake mode creates placeholder scripts, images, videos, and artifacts, which makes it useful for development and testing.

## Online Model Setup

Copy the environment template:

```bash
cp .env.example .env
```

Fill in your Volcengine Ark settings:

```env
ARK_API_KEY=your-ark-api-key
SHORTDRAMA_PROVIDER_MODE=ark
```

Run a low-cost smoke test:

```bash
shortdrama smoke-ark
```

## Common CLI Commands

Create a job:

```bash
shortdrama create
```

Inspect projects and jobs:

```bash
shortdrama projects
shortdrama jobs
shortdrama status <job_id>
shortdrama project-dashboard <project_id>
shortdrama project-latest <project_id>
```

Review and approve:

```bash
shortdrama review <job_id>
shortdrama approve-script <job_id>
shortdrama reject-script <job_id> --reason "The twist is not strong enough"
shortdrama regenerate-script <job_id> --notes "Make the female lead more decisive"

shortdrama approve-characters <job_id>
shortdrama reject-characters <job_id> --reason "Character identity is not clear enough"
shortdrama regenerate-character <job_id> <character_id>
```

Continue a project and handle failures:

```bash
shortdrama continue-project <project_id> --notes "Reuse approved project setup"
shortdrama retry-failed <job_id>
shortdrama cleanup-failed <job_id>
shortdrama failed-summary <job_id>
```

Prefer a guided menu?

```bash
shortdrama shell
```

## Review Gates

The pipeline has two required review states:

- `script_review_pending`: the generated script is waiting for approval. Character generation starts only after script approval.
- `character_review_pending`: generated character images are waiting for approval. Video generation starts only after character approval.

Only approved scripts and approved characters are copied into `project/latest`, so `continue-project` never reuses unreviewed creative assets.

## Script Quality Checks

After script generation, the pipeline writes a lightweight quality report:

```text
harness/script_quality_report.json
```

The quality harness only scores and warns. It does not rewrite, reject, or block the script. It currently checks:

- whether each shot is shorter than `4s` or longer than `10s`
- whether a shot is overloaded with too many actions, characters, or camera moves
- whether a shot contains more than one key dialogue line
- whether the declared episode duration differs too much from the sum of shot durations

`shortdrama review <job_id>` and `shortdrama project-dashboard <project_id>` show a concise script quality summary.

## Video Generation and Concurrency

Seedance jobs may spend time in queue, so the video stage supports bounded concurrency within one episode:

- default concurrency: `2`
- maximum concurrency: `5`
- episodes are still processed serially
- final composition always sorts by `shot_order`, not by completion time

Example configuration:

```env
SHORTDRAMA_SEEDANCE_CONCURRENCY=4
SHORTDRAMA_SEEDANCE_POLL_INTERVAL_SECONDS=15
SHORTDRAMA_SEEDANCE_MAX_WAIT_SECONDS=1800
```

## Artifact Layout

```text
outputs/
  projects/
    <project_id>/
      latest/
      runs/
        <job_id>/
          input.json
          status.json
          script/
          characters/
          shots/
          videos/
          harness/
          logs/
```

`outputs/` is ignored by git because it may contain model outputs, logs, SQLite state, and large video files.

## API Mode

Start the FastAPI service:

```bash
shortdrama-api
```

Create a job:

```bash
curl -X POST http://127.0.0.1:8000/jobs \
  -H "Content-Type: application/json" \
  -d '{"topic":"替嫁新娘逆袭","duration_seconds":60,"episode_count":1}'
```

The API is intended for future web frontends, operation dashboards, and external workflow schedulers.

## Development

```bash
source .venv/bin/activate
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 pytest -q
python -m compileall src/shortdrama_pipeline
```

Tests use fake providers by default. They do not call online models or consume credits.

## Security

Do not commit real API keys. Keep credentials in your local `.env`; only `.env.example` belongs in the repository.

If a real key is ever pasted into chat, logs, commits, or issues, rotate it in the Volcengine Ark console before continuing.

See [SECURITY.md](SECURITY.md) for details.

## Documentation

- Architecture: [中文](docs/ARCHITECTURE.md) / [English](docs/ARCHITECTURE.en.md)
- GitHub upload guide: [中文](docs/GITHUB_UPLOAD.md) / [English](docs/GITHUB_UPLOAD.en.md)
- Security policy: [SECURITY.md](SECURITY.md)

## Current Boundaries

This project focuses on backend automation. It is not a complete SaaS platform yet. It does not currently include:

- multi-user permissions
- a web-based visual editor
- cloud object storage integration
- billing or quota management
- a video timeline editor

Those pieces can be added once the backend workflow is stable.
