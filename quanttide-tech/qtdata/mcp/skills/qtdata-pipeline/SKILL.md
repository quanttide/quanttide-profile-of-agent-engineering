---
name: qtdata-pipeline
description: 通过量潮数据跑数据处理流水线。适用于列出与查看数据处理蓝图、按蓝图执行处理、查看作业每一步的结果、在本地与远端之间收发文件。触发场景：用户提到数据处理、蓝图、处理流水线、处理作业、文件收发。
---

# 量潮数据 · 数据处理

处理一次数据的过程是三步：**认蓝图 → 交输入 → 看作业**。蓝图（blueprint）定义输入契约、输出契约与流水线状态机，一次执行生成一条作业记录，逐步记下 resource、输入、输出与状态。

## 工具总览

| 工具 | 用途 | 对应接口 | 关键返回 |
|---|---|---|---|
| `list_providers` | 列出可用的文件收发通道 | `GET /providers` | 通道名（`dropbox`、`s3`） |
| `list_blueprints` | 列出全部蓝图摘要 | `GET /blueprints` | `name`、`description`、`contract_summary`、`pipeline`、`rules_count` |
| `get_blueprint` | 查看单个蓝图详情 | `GET /blueprints/{name}` | 完整 `contract`、`pipeline.states` / `pipeline.steps` |
| `run_blueprint` | 执行一次流水线 | `POST /blueprints/{name}/runs` | 作业记录 `id`、`status`、`steps`、`output` |
| `send_file` | 发文件到远端 | `POST /transfer/send` | `url` |
| `receive_file` | 从远端取文件 | `POST /transfer/receive` | 状态码 200 |
| `list_jobs` | 列出历史作业 | `GET /process/jobs` | 作业数组 |
| `get_job` | 查看单条作业 | `GET /process/jobs/{id}` | 作业详情 |
| `get_version` | 服务版本 | `GET /version` | `service`、`version` |

## 推荐工作流

1. 用户没说清用哪个蓝图时，先 `list_blueprints`，把 `name` 与 `description` 复述给用户挑，不要凭名字猜。
2. 执行前用 `get_blueprint` 看一眼 `contract.input.rules` 与 `pipeline`，确认输入形态与步骤数；步骤里会用到 `builtin:copy`、`python:<脚本>`、`bash:<脚本>` 三类执行资源。
3. 调 `run_blueprint`，必填 `customer_id` 与 `input_path`；`work_dir` 不传时由服务端按作业 ID 生成。
4. **执行前先停下**，把蓝图名、`customer_id`、`input_path` 复述给用户，等确认再跑——它在服务端真的执行命令并写工作目录。
5. 跑完读返回的作业记录；只看某一轮细节时用 `get_job`。

## 硬规则

- `input_path` 必须在服务端 `PIPELINE_INPUT_DIR` 之下，`work_dir` 必须在 `PIPELINE_WORK_ROOT` 之下，越界返回 400 `input_path is outside allowed root`。路径越界不是配置问题，不要改路径绕过，直接把这条限制告诉用户。
- 作业归属拆两件：提交人看令牌（`sub`），客户看 `customer_id` 参数。两者不是一回事，不要互相顶替；用户没说客户编号时先问，不要自己编，也不要把上一个客户的编号带进新一次调用。
- `run_blueprint` 和 `send_file` 都是会改变外部状态的动作，不在同一条回复里连着做完；用户同一句话里已明确要求「跑完直接发出去」时可跳过复述。
- `send_file` 返回的 `url` 是外发链接，不要写进公开文档或群消息，除非用户明确要求。
- 出错按状态码判：401 分三种——`invalid_token`（令牌无效）、`token_revoked`（已撤销）、`token_expired`（已过期），都让用户去账号中心重建令牌，不要当成系统故障；403 是令牌有效但无权代表这个客户，得让用户找管理员授权；400 参数非法（缺 `customer_id`、`input_path` 越界）；404 蓝图不存在；422 蓝图流水线不可执行；500 执行失败。500 时先 `get_job` 看哪一步断的，不要把原始错误当结论转述给用户。
- 作业记录里只有 `status` 为 `success` 才代表产出可用；`failed` 的作业也会留下 `steps`，用来看哪一步断的。
