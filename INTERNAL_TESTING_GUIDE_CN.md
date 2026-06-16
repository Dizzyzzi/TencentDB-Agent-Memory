# 公司内网拉取与测试说明

本文档给公司内网环境和 coding agent 使用。目标是：项目推到 GitHub 后，内网机器可以快速拉取、安装、打开/关闭记忆插件，并按统一口径开展 OpenClaw/SWE-Bench Pro 测试。

最后更新：2026-06-16

## 1. 项目在做什么

TencentDB Agent Memory 是一个 Agent 记忆插件，当前主要服务两类宿主：

- OpenClaw：通过 `index.ts` 注册插件、工具和 hooks。
- Hermes：通过 `hermes-plugin/memory/memory_tencentdb/` 中的 Python provider 调用 Node.js Gateway。

项目包含两条记忆能力：

- 长期记忆：L0 原始对话、L1 结构化事实、L2 场景块、L3 用户画像。核心代码在 `src/core/`。
- 短期记忆/上下文卸载：把长工具日志写入磁盘 `refs/*.md`，用 `offload-*.jsonl` 和 `mmds/*.mmd` 保留可追溯摘要，再把轻量 Mermaid/MMD 注入上下文。核心代码在 `src/offload/`。

本轮公司内网测试优先关注短期记忆压缩，也就是比较 OpenClaw 原始运行和 `offload.enabled=true` 后的成本、准确率、稳定性变化。

## 2. 仓库入口

| 路径 | 用途 |
| --- | --- |
| `README_CN.md` | 项目完整中文介绍和通用安装说明 |
| `package.json` | Node.js 依赖、构建命令、测试命令、OpenClaw 兼容版本 |
| `openclaw.plugin.json` | OpenClaw 插件声明和配置 schema |
| `index.ts` | OpenClaw 插件注册入口 |
| `src/core/` | 长期记忆 L0/L1/L2/L3 主逻辑 |
| `src/offload/` | 短期记忆、上下文压缩、MMD 注入主逻辑 |
| `src/gateway/` | Hermes/standalone 场景使用的 HTTP Gateway |
| `hermes-plugin/memory/memory_tencentdb/` | Hermes MemoryProvider 适配层 |
| `scripts/setup-offload.sh` | 推荐的 OpenClaw offload 一键开启/关闭脚本 |
| `scripts/openclaw-after-tool-call-messages.patch.sh` | OpenClaw after_tool_call messages 注入 patch，offload 依赖它 |
| `scripts/export-diagnostic.sh` | 导出 OpenClaw 日志、配置和记忆产物用于排查 |
| `测试方案.md` | 当前 SWE-Bench Pro 实验口径草案 |
| `SWE-bench-Pro-readme.md` | SWE-Bench Pro 上游使用说明副本 |

## 3. 内网环境要求

基础环境：

- Node.js `>=22.16.0`
- npm 或内网 npm 镜像
- bash、python3
- OpenClaw `>=2026.3.13`，以 `openclaw.plugin.json` 和 `package.json` 中的兼容配置为准
- 如跑 SWE-Bench Pro，需要 Docker 和对应 benchmark 数据/镜像
- 可用的大模型 endpoint/API key，要求兼容 OpenAI API 或能被 OpenClaw provider 调用

注意：

- 不要把 API key、内网 endpoint、GitHub token 提交到仓库。
- 内网如不能访问公网 npm，需要先配置公司 npm 镜像或准备离线依赖包。
- `npm install` 可能触发 `postinstall` 中的 OpenClaw patch 脚本；失败不会中断安装，但正式开 offload 前必须确认 patch 生效。

## 4. 拉取、安装、构建

```bash
git clone <GITHUB_REPO_URL>
cd TencentDB-Agent-Memory
npm install
npm run build
npm test
```

如果只做运行验证，`npm run build` 必须通过；`npm test` 用于基础单元测试，不等价于 OpenClaw 插件端到端测试。

如果内网 OpenClaw 支持从本地 npm 包安装，可以用：

```bash
npm pack
openclaw plugins install ./tencentdb-agent-memory-memory-tencentdb-*.tgz
openclaw gateway restart
```

如内网 OpenClaw 使用私有 registry，建议先发布到私有 registry，再执行：

```bash
openclaw plugins install @tencentdb-agent-memory/memory-tencentdb
openclaw gateway restart
```

## 5. OpenClaw offload 配置

推荐优先使用脚本，脚本会修改 `~/.openclaw/openclaw.json` 并自动备份。

查看状态：

```bash
bash scripts/setup-offload.sh --status
```

关闭 offload，作为 OFF 基线：

```bash
bash scripts/setup-offload.sh --disable
openclaw gateway restart
```

开启 offload，走远端/backend 模式：

```bash
bash scripts/setup-offload.sh \
  --enable \
  --user-id "<RUNNER_OR_MACHINE_ID>" \
  --backend-url "http://<OFFLOAD_BACKEND_HOST>:<PORT>" \
  --backend-api-key "<OPTIONAL_BACKEND_KEY>"
openclaw gateway restart
```

脚本会做四件事：

- 执行 `scripts/openclaw-after-tool-call-messages.patch.sh`，让 after_tool_call hook 能拿到 session messages。
- 设置 `plugins.slots.contextEngine = "memory-tencentdb"`。
- 设置 `plugins.entries.memory-tencentdb.config.offload.enabled = true`。
- 设置 `agents.defaults.compaction.mode = "safeguard"`。

脚本只负责 offload 相关配置；如果本轮实验要隔离“短期记忆”效果，长期记忆开关需要在 `openclaw.json` 中手动固定。

如果不用 backend，而是用本地 LLM 模式，需要手动把插件配置写成类似下面的形态。具体模型 provider 名称必须和内网 OpenClaw 的模型配置一致。

```jsonc
{
  "plugins": {
    "slots": {
      "contextEngine": "memory-tencentdb"
    },
    "entries": {
      "memory-tencentdb": {
        "enabled": true,
        "config": {
          "capture": { "enabled": false },
          "extraction": { "enabled": false },
          "recall": { "enabled": false },
          "embedding": { "provider": "none" },
          "report": { "enabled": true, "type": "local" },
          "offload": {
            "enabled": true,
            "mode": "local",
            "model": "<provider>/<model>",
            "temperature": 0.2,
            "defaultContextWindow": 200000,
            "mildOffloadRatio": 0.5,
            "aggressiveCompressRatio": 0.85,
            "mmdMaxTokenRatio": 0.2,
            "userId": "<RUNNER_OR_MACHINE_ID>"
          }
        }
      }
    }
  },
  "agents": {
    "defaults": {
      "compaction": {
        "mode": "safeguard"
      }
    }
  }
}
```

为了只测短期记忆，建议 OFF/ON 两组都显式关闭长期记忆相关开关：`capture.enabled=false`、`extraction.enabled=false`、`recall.enabled=false`、`embedding.provider=none`。这样结果更接近“只比较 context offload”的影响。

## 6. 关键运行产物

短期 offload 默认数据根目录：

```text
~/.openclaw/context-offload/<agent-name>/
```

重点看：

- `refs/*.md`：原始工具调用和大段结果，低层证据。
- `offload-<session-id>.jsonl`：每条 offload 记录、`node_id`、`result_ref`。
- `mmds/*.mmd`：Mermaid/MMD 任务图。
- `state.json`、`sessions-registry.json`：session 状态和映射。

长期记忆默认目录：

```text
~/.openclaw/memory-tdai/
```

排查时可导出诊断包：

```bash
bash scripts/export-diagnostic.sh /tmp
```

OpenClaw 常见日志位置：

- `~/.openclaw/logs/`
- `/tmp/openclaw/openclaw-*.log`

开启 `report.enabled=true` 后，插件会在日志里输出带 `METRIC` 标记的结构化事件，可用于统计 LLM 调用、pipeline 触发和 token 信息。

## 7. SWE-Bench Pro 测试原则

当前 `测试方案.md` 中的核心原则是：

> 单任务实验衡量插件对独立 SWE-Pro 任务的成本/准确率影响；50 连续任务实验衡量插件在同一对话 session 下对上下文累积压力的缓解效果。两者都必须把 main agent、短期 offload、长期 memory、harness 判分和失败重试拆开计量，不能只看 OpenClaw 最终 total token。

测试模式：

- 单任务模式：每个任务独立 session，分别跑 OFF 和 ON。
- 50 连续任务模式：同一个对话 session 连续执行 50 个任务，用来制造长上下文压力。

如果结果里写“全量 SWE-Bench Pro”，按 `测试方案.md` 当前约定，指公开可访问的 public set 全量 731 条；held-out 和 commercial 子集不纳入分母。

必须遵守：

- OFF/ON 双向跑：一半任务 `OFF -> ON`，另一半 `ON -> OFF`，抵消 provider prompt cache 顺序优势。
- 50 连续任务模式必须固定任务顺序，OFF 和 ON 使用完全相同的 50-task 排列。
- 长程 session 连续的是对话上下文，不是代码仓库状态。每个 task 开始前都必须 checkout/reset 到该 task 的 clean base commit。
- 网络/API 失败单独计数，不要把失败任务的 `token=0` 计入节省统计。
- 短期记忆成本包含 L1、L1.5 boundary 判断、L2/MMD、L3 压缩或替换等相关调用。
- 每张结果表都写清楚分母：`attempted_tasks`、`completed_agent_tasks`、`evaluated_tasks`、`resolved_tasks`、`invalid_tasks`、`api_failed_tasks`、`timeout_tasks`。

建议至少输出三张标准表：

- `task_runs`：每个 task/mode/order 一行，含 instance、repo、base commit、session id、模型、插件配置快照、resolved 状态、失败类型。
- `llm_calls`：每次 main/offload/long-memory LLM 调用一行，含 provider token、cacheRead/cacheWrite、latency、retry。
- `eval_results`：harness 判分结果一行，含 FAIL_TO_PASS、PASS_TO_PASS、patch apply、测试超时等。

## 8. 指标口径

成本指标至少拆成三层：

- 主调用非缓存口径：`main_uncached_input + main_output`。
- 主调用 provider 总量口径：`main_uncached_input + main_cached_input + main_output + reasoning/cache_write`。
- 整体口径：主调用 provider 总量 + 短期记忆相关 provider 总量。

准确率和完成度：

- `resolved / evaluated_tasks`
- `resolved / attempted_tasks`
- 失败类型细分：环境失败、agent 超时、API 失败、patch 不可应用、测试超时、空 patch、修改测试文件等。

长程 session 额外按 task index 分桶：

- 第 1-10、11-20、21-30、31-40、41-50 个任务分别统计 token 和 resolved。
- 记录每个 task 开始前 session 累计消息数、估算上下文 token、context window 使用率、是否触发压缩/删除/替换、压缩前后 token。

## 9. 给内网 coding agent 的最小执行指令

可以直接把下面这段交给内网 agent：

```text
先阅读 INTERNAL_TESTING_GUIDE_CN.md、测试方案.md、package.json、openclaw.plugin.json。
不要改 benchmark 数据和任务顺序。
先执行 npm install、npm run build、npm test。
再用 scripts/setup-offload.sh --status 检查配置。
OFF 组必须关闭 offload；ON 组必须开启 offload 并确认 contextEngine slot 指向 memory-tencentdb。
每个 SWE-Pro task 开始前 reset 到自己的 base commit。
API/网络失败、harness 失败、agent 逻辑失败分开记录。
保留 raw JSONL 日志，再产出 task_runs、llm_calls、eval_results 三张表。
```

## 10. 常见问题

- patch 脚本失败：执行 `DEBUG=1 bash scripts/openclaw-after-tool-call-messages.patch.sh`，确认 OpenClaw 安装路径和版本。
- ON 组没有 offload 产物：检查 `plugins.slots.contextEngine`、`offload.enabled`、Gateway 是否重启、日志中是否有 `[context-offload]`。
- token 看起来没有下降：先区分 main agent token、provider cache token、offload 额外 token 和整体 token。长程 session 后半段才可能体现收益。
- 50 连续任务结果污染：确认每个 task 的代码 workspace 已 reset 到 base commit，不能让上一个任务的 patch 留到下一个任务。
- 结果无法复现：记录 run order、cache domain、模型名、temperature、prompt hash、插件配置快照和任务顺序。
