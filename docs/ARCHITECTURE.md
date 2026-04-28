# Architecture

`shortdrama-pipeline` is a lightweight backend-first workflow for Chinese short-drama generation.

## Core Flow

```text
create job
  -> generate Chinese script
  -> write script quality report
  -> script review pending
  -> approve script
  -> generate character images
  -> character review pending
  -> approve characters
  -> generate Seedance shot videos
  -> compose final episode videos
```

The pipeline intentionally keeps two manual gates:

- Script approval before character generation.
- Character approval before video generation.

Only approved script and character assets are copied into `project/latest`, so `continue-project` never reuses unreviewed creative assets.

## Main Modules

- `config.py`: environment and `.env` settings.
- `models.py`: Pydantic request, job, script, quality, asset, and video models.
- `prompts.py`: Chinese prompt builders for script, character images, and Seedance shots.
- `providers.py`: fake and Ark-backed providers for Seed, Seedream, and Seedance.
- `pipeline.py`: state machine and orchestration.
- `harness.py`: hook interface plus warning-only script quality checks.
- `storage.py`: SQLite job/project metadata and local artifact storage.
- `cli.py`: local command-line control surface.
- `api.py`: FastAPI surface for future frontend integration.
- `composer.py`: ffmpeg episode composition.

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

`outputs/` is ignored by git because it may contain paid model outputs, logs, SQLite state, and large media files.

## State Semantics

User-facing project stages:

- 剧本生成中
- 剧本待审核
- 剧本已批准
- 人物生成中
- 人物待审核
- 人物已批准
- 视频生成中
- 已完成

Technical failures are stored on the job as `failed`, with `failed_phase` and `last_error` for debugging.

## Video Generation

Seedance generation is concurrent within one episode and serial across episodes.

- Default concurrency: `2`
- Maximum concurrency: `5`
- Composition order: always sorted by `shot_order`

This preserves scene order even when individual Seedance tasks finish out of order.

