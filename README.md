# 中文短剧生产流水线

轻量后端优先的中文短剧生产流水线。第一版支持中文剧本生成、人物图生成、人工审核、分镜视频生成和成片拼接。

当前同时提供两种使用方式：

- `shortdrama-api`：HTTP API 方式，适合后续接前端或外部系统。
- `shortdrama`：本地 CLI 方式，直接驱动后端能力，不需要手动发 `POST` 请求。

## 本地运行

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest
shortdrama-api
```

CLI 入口：

```bash
shortdrama --help
```

## 环境变量

- `ARK_API_KEY`：火山方舟 API Key。
- `SHORTDRAMA_OUTPUT_DIR`：Artifact 输出目录，默认 `outputs`。
- `SHORTDRAMA_DB_PATH`：SQLite 路径，默认 `outputs/shortdrama.sqlite3`。
- `SHORTDRAMA_PROVIDER_MODE`：模型模式，支持 `auto`、`ark`、`fake`，默认 `auto`。
- `SHORTDRAMA_SEEDANCE_CONCURRENCY`：同一集内 Seedance 并发数，默认 `4`，最高 `5`。
- `SHORTDRAMA_SEEDANCE_POLL_INTERVAL_SECONDS`：Seedance 任务轮询间隔，默认 `15` 秒。
- `SHORTDRAMA_SEEDANCE_MAX_WAIT_SECONDS`：单个 Seedance 任务最大等待时间，默认 `1800` 秒。

可以复制 `.env.example` 为 `.env` 后填写：

```bash
cp .env.example .env
```

真实线上模式建议：

```env
ARK_API_KEY=你的火山方舟密钥
SHORTDRAMA_PROVIDER_MODE=ark
```

低成本连通性测试：

```bash
shortdrama smoke-ark
```

## CLI 常用命令

创建新任务：

```bash
shortdrama create
```

这个命令会直接在命令行里交互提问主题、时长、集数。

列出项目与任务：

```bash
shortdrama projects
shortdrama jobs
```

查看某个任务或项目：

```bash
shortdrama status <job_id>
shortdrama review <job_id>
shortdrama open <job_id>
shortdrama project-latest <project_id>
shortdrama project-dashboard <project_id>
```

其中 `project-latest` 不只是打印路径，还会展示：

- 当前项目剧名
- 人物名单
- 集数与最近一集标题
- latest 下的剧本、人物、成片路径

继续推进或续生产：

```bash
shortdrama reject-script <job_id> --reason "反转不够狠"
shortdrama regenerate-script <job_id> --notes "女主更强势"
shortdrama approve-script <job_id>
shortdrama reject-characters <job_id> --reason "假千金不够跋扈"
shortdrama regenerate-character <job_id> <character_id>
shortdrama approve-characters <job_id>
shortdrama continue <job_id>
shortdrama continue-project <project_id> --notes "沿用项目设定继续生成"
shortdrama retry-failed <job_id>
shortdrama cleanup-failed <job_id>
shortdrama failed-summary <job_id>
```

`continue-project` 会默认沿用该项目最近一次已批准的剧本和人物，直接生成新的 run。
只有明确批准后的剧本和人物会沉淀到项目 `latest`，未审核内容不会作为续生产基线。
`retry-failed` 会基于失败任务所属项目重新开一个新 run。
`cleanup-failed` 会把失败 run 软删除到 `outputs/trash/...`，不直接物理删除。

## CLI 交互菜单

如果你希望少记命令，可以直接进入交互菜单：

```bash
shortdrama shell
```

目前菜单支持：

1. 创建新项目/新任务
2. 列出项目
3. 查看 `project latest`
4. 按项目继续生产
5. 列出任务
6. 查看任务状态
7. 审核任务
8. 批准剧本
9. 批准人物
10. 打开任务目录
11. 软删除失败任务
12. 重试失败任务
13. 项目工作台
14. 查看失败任务摘要
0. 退出

shell 里的大多数项目/任务操作都支持先列出候选项，再通过编号选择，不需要手动输入完整 ID。

## 审核门槛与项目状态

流水线保留两个强制人工审核点：

- 剧本生成后进入 `script_review_pending`，只有批准剧本后才会生成人物。
- 人物生成后进入 `character_review_pending`，只有批准人物后才会生成视频。

项目工作台会用中文阶段展示当前进度：

- 剧本生成中
- 剧本待审核
- 剧本已批准
- 人物生成中
- 人物待审核
- 人物已批准
- 视频生成中
- 已完成

`project-dashboard` 和 `review` 会在剧本待审核时显示剧本质检摘要，帮助你决定是否批准或重生剧本。

## 剧本质量质检

剧本生成完成后、进入审核前，流水线会生成轻量质检报告：

```text
harness/script_quality_report.json
```

质检只做评分和告警，不会自动重写、不自动拒绝、不阻塞流程。第一版检查重点：

- 单个 shot 是否低于 `4s` 或高于 `10s`
- 单个 shot 是否动作、人物、镜头语言过载
- 单个 shot 是否有超过一条关键对白
- 分集声明时长和 shot 合计时长是否偏差过大

这些告警会在 CLI 里显示为“剧本质检”，最终仍由人工决定是否批准。

## 人物生成日志

当人物阶段开始时，CLI 会直接在终端打印逐角色日志。由于 Seedream 一次只生成一张图，所以会按人物逐个打印，例如：

```text
开始生成人物：林晚（female_lead）
人物已生成：林晚
本地图片：/abs/path/approved.png
参考图 URL：https://...
开始生成人物：沈砚（male_lead）
人物已生成：沈砚
...
```

这部分在以下命令里都会直接看到：

```bash
shortdrama approve-script <job_id>
shortdrama continue <job_id>
shortdrama shell
```

## Fake 模式端到端验证

未设置 `ARK_API_KEY` 时，系统自动使用 fake provider，便于本地验证状态机、Artifact、CLI 和 API。

```bash
shortdrama-api
curl -X POST http://127.0.0.1:8000/jobs \
  -H "Content-Type: application/json" \
  -d '{"topic":"替嫁新娘逆袭","duration_seconds":60,"episode_count":1}'
```

返回 `job_id` 后：

```bash
shortdrama status <job_id>
shortdrama review <job_id>
shortdrama continue <job_id>
shortdrama continue <job_id>
shortdrama open <job_id>
```

第一次 `continue` 会从剧本审核推进到人物审核，第二次 `continue` 会从人物审核推进到 fake 视频生成和拼接完成。

## 镜头时长约束

为避免真实 Seedance 接口因为单镜头时长过长或过短而报错，脚本生成 prompt 已经明确要求：

- 每个 `shot.duration_seconds` 必须大于等于 `4` 且小于等于 `10`

同时流水线在视频阶段仍保留兜底逻辑：

- `<4s` 的镜头会与相邻镜头合并
- `>10s` 的镜头会拆成多个合法片段

## 视频并发

视频阶段支持同一集内并发生成，不同集仍然串行。

- 默认并发数：`2`
- 最大并发数：`5`
- 环境变量：`SHORTDRAMA_SEEDANCE_CONCURRENCY`
- 拼接始终按 `shot_order` 保证镜头顺序正确

真实 Seedance 任务可能需要排队，轮询等待时间可以通过环境变量调大：

```env
SHORTDRAMA_SEEDANCE_POLL_INTERVAL_SECONDS=15
SHORTDRAMA_SEEDANCE_MAX_WAIT_SECONDS=1800
```

## 剧本阶段容错

真实 Seed 生成剧本时，如果模型偶尔返回了格式不完整的 JSON，流水线现在会按下面的顺序兜底：

- 先把原始响应写入 `logs/model_calls.jsonl`
- 首次 JSON 解析失败时，自动发起一次“修复为严格 JSON”的二次请求
- 如果脚本阶段整体仍失败，流水线会自动重试一次完整的剧本生成

这样可以显著降低单次坏 JSON 直接打断整条链路的概率。

如果你更偏向 CLI，可以直接这样走完整流程：

```bash
shortdrama create
shortdrama review <job_id>
shortdrama approve-script <job_id>
shortdrama approve-characters <job_id>
shortdrama project-latest <project_id>
```
