# 量潮课堂 · WorkBuddy 连接器

qtclass 接入 WorkBuddy 的连接器资产包，按开放平台 MCP + `token` 认证方案写。工具一一对应 `qtclass/src/provider` 的路由，未新增语义。

| 文件 | 内容 |
|:--|:--|
| `connector-meta.json` | 目录元数据：名称、描述、示例、`source`、`auth_mode` |
| `mcp.json` | 远程 MCP 连接参数，`Authorization: Bearer ${QTCLASS_TOKEN}` 注入 |
| `token-schema.json` | 用户填令牌的表单 |
| `icon.svg` | 图标（占位，替换为正式标识） |
| `skills/qtclass-learning/SKILL.md` | 教 Agent 查课程、开播放器、按任务回写，含六条硬规则 |

## 认证

`auth_mode` 取 `token`。令牌由 qtcloud-auth 签发，与量潮数据同一套账号；长期令牌（PAT）已上线（provider v0.1.0-beta.4，`qtpat_` 前缀，`POST/GET /tokens`、`DELETE /tokens/{id}` 撤销即时生效），申请入口是账号中心的「访问令牌」页。

**qtclass 侧目前没有校验这一步。** `POST /completions` 等写路由只把 `Authorization` 原样转发给学习云（`internal/handler/proxy.go`），学习云的 `/completions`、`/learners` 等路由没有鉴权中间件；课程云的播放器契约也不需认证。未带令牌不报 401，带个乱写的字符串也一样写进去——`auth_mode: token` 眼下只是表单口径，不是安全边界。

公开上架前必须补真正的校验，落点二选一：qtclass provider 加中间件调 qtcloud-auth 的 `/userinfo`，或由前置 MCP Server 校验后再转发。当前只有 MCP Server 在建，按后者写。

`learner_id` 由请求参数指定，不从令牌推导——谁被记住只看这个字段。归属能对但不可靠：学员记录的 `user_id` 应当等于 auth 的 `sub`（客户端建学员时从 JWT 取 `sub` 写入），可 MCP Server 据此核对；但 `user_id` 在 toolkit 里只是可选字段，学习云不解释它、provider 也不校验，**当前归属由客户端自报**，所以这层核对只能当卫生习惯，不能当安全边界，待 provider 侧鉴权落地才对硬。

回写单位是学员 × 任务。旧版按 `criterion_id` 记账、带标准白名单与幂等处理的 `CompletionProxy` 仍在代码里，但路由已切走（`cmd/server/main.go` 里 `_ = completionProxy`），实际生效的是学习云的 Completion 契约：`learner_id` + `task_id` + `status`，既不查重也不做标准校验。所以 SKILL 按当前生效的契约写，不按旧代理写。

不选 `server-side` OAuth：qtclass 没有对外的 OAuth 授权端点，PAT 是现成可用的授权形态。

## 提交前待补

- **MCP Server**：provider 是普通 HTTP JSON 接口，不是 MCP。需要一个在它前面的 MCP Server，把上表工具映射成 MCP 工具、每请求调一次 `/userinfo` 校验令牌（不缓存），并把 `learner_id` 按「`learner.user_id` == 令牌 `sub`」核实后覆盖，部署到 HTTPS 主机；
- **主机地址**：`mcp.json` 的 `url` 是占位，部署后填实际地址（远程 MCP 必须 HTTPS）；
- **图标**：现为占位图，换成正式标识；
- **重复回写**：学习云不查重，同人同任务再提一条就多一条记录。要幂等得在 MCP Server 侧做（先查再改），provider 不管；
- **版本字段**：`version` 与 `minWorkbuddyVersion` 未填，定稿时补；
- **死链确认**：`/progress`、`/proposals` 上游已断，SKILL 里已写明不可调用；若决定恢复，先修上游再改 SKILL，不要只改文档。

## 提交路径

发布管理 → 连接器 → 目录打包提交审核 → 通过后转「待发布」→ 点发布上架 Connector 市场。上线后任何改动递增版本重新提审。审核口径约 7 个工作日，三道安全扫描。
