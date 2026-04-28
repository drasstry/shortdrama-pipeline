# Shortdrama Pipeline

中文 | [English](README.en.md)

面向中文短剧生产的轻量自动化流水线：输入一个主题，系统生成中文短剧剧本、主体人物形象、分镜视频，并把视频片段拼接成单集成片。

它不是一个重型平台，而是一个适合内部创作、运营验证和模型链路实验的后端优先工具。你可以先用 CLI 跑完整流程，后续再接 Web 前端或工作流系统。

## 它能做什么

- 生成中文短剧剧本：调用 Seed 2.0 产出剧名、人设、分集剧情和 shot 分镜。
- 人工审核关键节点：剧本审核通过后才生成人物，人物审核通过后才生成视频。
- 生成人物参考图：调用 Seedream 为每个主体人物逐个生成定妆图。
- 保持人物一致性：Seedance 视频生成时会带入已批准的人物参考图 URL。
- 生成并拼接视频：调用 Seedance 2.0 按 shot 生成视频，再用 ffmpeg 拼接每集。
- 续生产同一项目：沿用已批准的剧本和人物形象，继续生成新的 run。
- 本地 fake 模式：没有 API Key 也能跑通状态机、CLI、Artifact 和测试。

## 适合谁

- 想快速验证“AI 短剧生产链路”的开发者。
- 想批量尝试中文短剧题材和人设的内容团队。
- 想把 Seed / Seedream / Seedance 串成稳定后端流程的工程团队。
- 想先做 CLI 和 API，再逐步接前端的产品原型团队。

## 工作流

```text
输入主题、时长、集数
  -> Seed 2.0 生成中文剧本
  -> 脚本质量质检
  -> 剧本待审核
  -> 批准剧本
  -> Seedream 逐角色生成人物图
  -> 人物待审核
  -> 批准人物
  -> Seedance 2.0 并发生成 shot 视频
  -> ffmpeg 拼接成片
  -> completed
```

两个审核点是有意保留的：短剧质量高度依赖剧本和人物形象，系统不会在你确认前自动进入下一阶段。

## 快速开始

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
shortdrama --help
```

如果你暂时没有火山方舟 API Key，也可以直接使用 fake 模式验证流程：

```bash
shortdrama create
shortdrama review <job_id>
shortdrama approve-script <job_id>
shortdrama approve-characters <job_id>
shortdrama project-latest <project_id>
```

fake 模式会生成本地占位脚本、人物图和视频文件，适合开发和测试。

## 使用线上模型

复制环境变量模板：

```bash
cp .env.example .env
```

填写你的火山方舟配置：

```env
ARK_API_KEY=你的火山方舟密钥
SHORTDRAMA_PROVIDER_MODE=ark
```

低成本连通性测试：

```bash
shortdrama smoke-ark
```

## CLI 常用命令

创建任务：

```bash
shortdrama create
```

查看项目和任务：

```bash
shortdrama projects
shortdrama jobs
shortdrama status <job_id>
shortdrama project-dashboard <project_id>
shortdrama project-latest <project_id>
```

审核与继续：

```bash
shortdrama review <job_id>
shortdrama approve-script <job_id>
shortdrama reject-script <job_id> --reason "反转不够狠"
shortdrama regenerate-script <job_id> --notes "女主更强势"

shortdrama approve-characters <job_id>
shortdrama reject-characters <job_id> --reason "人物辨识度不够"
shortdrama regenerate-character <job_id> <character_id>
```

项目续生产和失败处理：

```bash
shortdrama continue-project <project_id> --notes "沿用项目设定继续生成"
shortdrama retry-failed <job_id>
shortdrama cleanup-failed <job_id>
shortdrama failed-summary <job_id>
```

如果你不想记命令，可以进入交互菜单：

```bash
shortdrama shell
```

## 审核门槛

流水线有两个强制审核点：

- `script_review_pending`：剧本待审核。只有批准剧本后才会生成人物图。
- `character_review_pending`：人物待审核。只有批准人物后才会生成视频。

只有已批准的剧本和人物会沉淀到项目 `latest`，所以 `continue-project` 不会复用未审核资产。

## 脚本质量质检

剧本生成完成后，系统会自动生成轻量质检报告：

```text
harness/script_quality_report.json
```

质检只做评分和告警，不会自动重写、不自动拒绝、不阻塞流程。当前检查：

- 单个 shot 是否低于 `4s` 或高于 `10s`
- 单个 shot 是否动作、人物、镜头语言过载
- 单个 shot 是否超过一条关键对白
- 分集声明时长和 shot 合计时长是否偏差过大

`shortdrama review <job_id>` 和 `shortdrama project-dashboard <project_id>` 会直接显示质检摘要。

## 视频生成与并发

Seedance 生成通常需要排队，因此视频阶段支持同一集内并发：

- 默认并发数：`2`
- 最大并发数：`5`
- 不同集之间暂时串行
- 拼接始终按 `shot_order` 排序，不按完成先后排序

配置示例：

```env
SHORTDRAMA_SEEDANCE_CONCURRENCY=4
SHORTDRAMA_SEEDANCE_POLL_INTERVAL_SECONDS=15
SHORTDRAMA_SEEDANCE_MAX_WAIT_SECONDS=1800
```

## Artifact 目录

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

`outputs/` 默认不会提交到 git，因为它可能包含模型输出、日志、SQLite 数据库和大体积视频。

## API 模式

启动 FastAPI 服务：

```bash
shortdrama-api
```

创建任务：

```bash
curl -X POST http://127.0.0.1:8000/jobs \
  -H "Content-Type: application/json" \
  -d '{"topic":"替嫁新娘逆袭","duration_seconds":60,"episode_count":1}'
```

API 适合后续接 Web 前端、运营后台或外部调度系统。

## 开发

```bash
source .venv/bin/activate
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 pytest -q
python -m compileall src/shortdrama_pipeline
```

当前项目包含 fake provider，测试不会调用线上模型，也不会消耗额度。

## 安全

不要提交真实 API Key。把密钥放在本地 `.env` 中，仓库只提交 `.env.example`。

如果你曾经把真实 Key 粘贴到聊天、日志、commit 或 issue 里，请立即在火山方舟后台轮换密钥。

更多说明见 [SECURITY.md](SECURITY.md)。

## 文档

- 架构说明：[中文](docs/ARCHITECTURE.md) / [English](docs/ARCHITECTURE.en.md)
- GitHub 发布指南：[中文](docs/GITHUB_UPLOAD.md) / [English](docs/GITHUB_UPLOAD.en.md)
- 安全说明：[SECURITY.md](SECURITY.md)

## 当前边界

这个项目优先解决后端自动化链路，还不是完整 SaaS 平台。当前不包含：

- 多用户权限
- Web 可视化编辑器
- 云端对象存储集成
- 支付和额度管理
- 视频时间线编辑器

这些能力可以在后端状态机更稳定之后继续扩展。
