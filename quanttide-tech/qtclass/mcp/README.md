# 量潮课堂 · WorkBuddy 连接器

qtclass 接入 WorkBuddy 的连接器资产包，按开放平台 MCP + `token` 认证方案写。工具一一对应 `qtclass/src/provider` 的路由，未新增语义。

| 文件 | 内容 |
|:--|:--|
| `connector-meta.json` | 目录元数据：名称、描述、示例、`source`、`auth_mode` |
| `mcp.json` | 远程 MCP 连接参数，`Authorization: Bearer ${QTCLASS_TOKEN}` 注入 |
| `token-schema.json` | 用户填令牌的表单 |
| `icon.svg` | 图标（占位，替换为正式标识） |
| `skills/qtclass-learning/SKILL.md` | 教 Agent 查课程、开播放器、按标准回写，含五条硬规则 |

## 认证

`auth_mode` 取 `token`：令牌由量潮课堂账号体系签发，MCP Server 收到后原样透传给学习云，学员身份以令牌为准。所以 `submit_completion` 只传 `criterion_id` 与 `status`，`learner_id` 由服务端从认证态取——令牌决定记录记到谁名下，Agent 不碰这个字段。

不选 `server-side` OAuth：qtclass 的账号体系当前没有对外的 OAuth 授权端点，走云端托管授权要先把授权服务器建起来。

## 提交前待补

- **MCP Server**：provider 是普通 HTTP JSON 接口，不是 MCP。需要一个在它前面的 MCP Server，把上表工具映射成 MCP 工具，部署到 HTTPS 主机；
- **主机地址**：`mcp.json` 的 `url` 与 `token-schema.json` 的 `docUrl` 都是占位，部署后填实际地址（远程 MCP 必须 HTTPS）；
- **图标**：现为占位图，换成正式标识；
- **版本字段**：`version` 与 `minWorkbuddyVersion` 未填，定稿时补；
- **死链确认**：`/progress`、`/proposals` 上游已断，SKILL 里已写明不可调用；若决定恢复，先修上游再改 SKILL，不要只改文档。

## 提交路径

发布管理 → 连接器 → 目录打包提交审核 → 通过后转「待发布」→ 点发布上架 Connector 市场。上线后任何改动递增版本重新提审。审核口径约 7 个工作日，三道安全扫描。
