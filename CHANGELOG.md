# CHANGELOG

## [Unreleased]

- qtclass 连接器资产包迁出本仓：正本移至 qtclass 仓 `manifests/mcp/` 并发 `mcp/v0.1.0`，本仓 `quanttide-tech/qtclass/` 目录清空移除（迁出时修正 README 过时项——现网 provider 已发至 `provider/v0.1.5`，身份校验已在线上；网关 `/qtclass/*` 逐条定义、`/mcp` 路由待补）；qtdata 连接器包仍在 `quanttide-tech/qtdata/mcp/`

- qtclass 连接器提交 WorkBuddy 开放平台审核（2026-12-09，连接器 ID `oc_2de4b298071d2543`，状态审核中）：包内补必填基础字段 `name`/`description` 与 `version`（首版 `0.1.0`，平台硬校验，占位符 URL 也过不了合法性校验）；`mcp.json` 的 url 按网关预定填 `https://api.quanttide.com/qtclass/mcp`（端点尚未部署，当前 404）；服务类目选「工具 - 预约/报名」（教育类目要资质材料）；自测对 token 型连接器可跳过；实际提交流程四步写进包内 README

- qtclass 连接器按 provider 重写后的现状重写（provider 2026-12-08 20:53 起为仓内自持内容服务，播放器/排期/任务/完成记录端点整体下线，现行路由 `/courses`、`/cohorts`、`/content`、`/me`、`/enroll`、`/enrollments`、`/admin/enrollments`）：工具表改为五条（查课程、查班级、看登录人、报名、查我的报名），认证口径反转为「provider 真的校验」（toolkit `pkg/identity` 回查 `/userinfo`，401 分 `token_revoked`/`token_expired`/`authorization required`、502 `auth upstream unavailable`），报名归属改由服务端从令牌 `sub` 取、幂等由服务端保证，`learner_id` 自报与重复回写两段论述作废；`GET /content`、`/admin/enrollments` 不暴露（最小权限）

- 新增 `quanttide-tech/qtdata/mcp/`、`quanttide-tech/qtclass/mcp/`：两个产品接入 WorkBuddy 的连接器资产包（connector-meta.json、mcp.json、token-schema.json、icon.svg、skills/*/SKILL.md、README），工具清单按各自 provider 的实际路由写，按公开上线走 token 认证，鉴权落在待建的 MCP Server 上

- qtdata 连接器认证口径落定：令牌由 qtcloud-auth 签发（与量潮课堂同一套账号，不独立签发），PAT `qtpat_` 已上线（provider v0.1.0-beta.4，`POST/GET /tokens`、`DELETE /tokens/{id}` 撤销即时生效）；`token-schema.json` 的 docUrl 指账号中心根域（深链 `/tokens` 直开 404），README 记明 `customer_id` 须由前置 MCP Server 按令牌覆盖

- qtclass 连接器按代码现状纠正：回写单位是学员 × 任务（`learner_id` + `task_id` + `status`），不是 `criterion_id`——按标准记账带白名单与幂等的旧 CompletionProxy 路由已切走（`main.go` 里 `_ = completionProxy`），SKILL 与 connector-meta 按生效契约重写；`docUrl` 落账号中心根域；README 记明 qtclass 与学习云两侧都不校验令牌、未带令牌也不拒，鉴权与去重待前置 MCP Server

- 两个连接器补账号标识口径（按 qtcloud-auth 回函）：能当标识的只有 `sub`，`username`/`email`/`phone`/`nickname` 均可变，`/userinfo` 的 `updated_at` 实为创建时间；`sub` 是「谁在操作」、`customer_id` 是「为谁干活」，qtdata 侧按「请求带 customer_id + MCP Server 查代表权授权表」写，不裸信请求体；qtclass 侧按 `learner.user_id` == `sub` 核实学员归属；PAT `scope` 只保留 `pat` 一个值，越权判定归 MCP Server，撤销每请求校验不缓存

- 按 qtcloud-auth 回函补齐三处：撤销/过期分 `invalid_token`、`token_revoked`、`token_expired` 三码，`expires_in_days` 不传或 0 为不过期、上限 3650 天，`role` 只有 `admin`/空、不建客户维度（员工认定与客户代表权都放 qtdata 授权表，不加 `role=staff`）；qtclass 侧注明 `learner.user_id` 当前由客户端自报、核对只算卫生习惯而非安全边界

- hermes 接入 MiniMax 官方（内置 `minimax-cn`，端点 `https://api.minimaxi.com/anthropic`，密钥环境变量 `MINIMAX_CN_API_KEY`）；`hermes --provider minimax-cn -m MiniMax-M4` 实测通过，默认模型不变

- zed 新增 MiniMax 官方 provider（`https://api.minimaxi.com/v1`，3 个可用模型 MiniMax-M4 / M3.1-Flash / M3，其余旧型号端点已下线）；pi 侧同名能力以 `minimax-official` 独立 provider 配置

- hermes 新增 591ll 用户 provider 插件（`~/.hermes/plugins/model-providers/xingshu/`，base `https://mintel.591ll.com/ai/api/v1`，密钥环境变量 `XINGSHU_591LL_API_KEY`）；`hermes --provider 591ll -m deepseek-v4-pro` 实测通过，默认模型仍为 deepseek-flash

- 恢复 591ll（星枢无极）provider：base `https://mintel.591ll.com/ai/api/v1`，按线上 26 模型重建（补 xsbd/glm-5.3、glm-5.3-b、minimax-m4，剔除已下线的 kimi-k3.1-pro-highspeed）；live 侧 pi models.json/auth.json、Zed settings.json + keychain 同步恢复

- hermes 默认模型改 deepseek / deepseek-flash（原 xiaomi-token-plan / mimo-v2.6-flash）：live config.yaml、镜像 config.yaml、model-setup.md 同步；pi 默认模型同步改 deepseek / deepseek-flash

- 移除 591ll provider：zed 镜像 settings.json 与 README 同步 live（live 侧 pi models.json/auth.json、Zed keychain 项已删）

## Unreleased

### 新增

- 新增 `contexts/` 目录：场景上下文记录（与 loops 互补）
- 新增 `contexts/second-brain-init.md`：领域第二大脑初始化场景（新建领域第二大脑、聚合容器、已有仓库补全）
- 同步更新 README / AGENTS 目录结构

### 变更

- `zed/settings.json` 镜像同步：新增 591ll（星枢无极，`https://mintel.591ll.com/ai/api/v1`，24 模型，key 存 OS keychain 不入库）、`agent_servers` 补 pi-acp、主力模型随本机改为 zai GLM 5.3 Flash；`zed/README.md` 同步
- 拆分 AGENTS 与 CONTRIBUTING：目录结构、维护规范、提交指针移入新增的 CONTRIBUTING.md，AGENTS.md 只留角色、判据与任务单元
- 扩充 `contexts/second-brain-init.md`：合并脱敏对话内容，新增「背景与体系」「对话流程总览」「格式规范与契约」「关键决策记录」章节，并强化命名惯例（命名规则、仓库命名模式、领域统一结构）
- 仓库按领域一级文件夹重构：`asset-init` 更名 `second-brain-init`，归入 `quanttide-asset/contexts/`，原始对话移至 `quanttide-asset/sessions/`；未归领域内容存 `default/`

## 0.1.0 — 2026-06-22

- 初始化智能体工程工作档案仓库
