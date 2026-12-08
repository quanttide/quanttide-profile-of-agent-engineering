# 量潮数据 · WorkBuddy 连接器

qtdata 接入 WorkBuddy 的连接器资产包，按开放平台 MCP + `token` 认证方案写。工具一一对应 provider 服务的 HTTP 路由，未新增语义。

| 文件 | 内容 |
|:--|:--|
| `connector-meta.json` | 目录元数据：名称、描述、示例、`source`、`auth_mode` |
| `mcp.json` | 远程 MCP 连接参数，`Authorization: Bearer ${QTDATA_TOKEN}` 注入 |
| `token-schema.json` | 用户填令牌的表单 |
| `icon.svg` | 图标（占位，替换为正式标识） |
| `skills/qtdata-pipeline/SKILL.md` | 教 Agent 认蓝图、交输入、看作业，含五条硬规则 |

## 名字与后端

对外名是「量潮数据」（qtdata）。工具对应的服务代码在 `qtcloud-data` 仓的 `src/provider`——那是量潮数据云，与量潮数据不是同一个东西：量潮数据是接数据处理订单的业务平台（看板、交付、客户协作），量潮数据云是数据工程平台（蓝图、流水线、作业）。

本包把 provider 那套能力挂在量潮数据名下。若判定这套能力应当以量潮数据云对外，目录、`source` 与名称要一起改，不能只改一处。

## 认证

`auth_mode` 取 `token`：公开上线的前提。provider 自身九条路由没有鉴权，`run_blueprint` 会在服务端按 `PIPELINE_INPUT_DIR` / `PIPELINE_WORK_ROOT` 执行 `bash:` / `python:` 资源——所以鉴权必须由前置的 MCP Server 承担：校验令牌、把令牌对应的账号带进 `customer_id` 与作业记录，未带令牌直接拒。

令牌由谁签发尚未定。量潮课堂那侧已有 qtcloud-auth 签发的账号令牌，量潮数据若并入同一套账号体系，此处填同一签发方的令牌即可；若独立签发，`token-schema.json` 的 `docUrl` 指向自己的申请页。

## 提交前待补

- **MCP Server**：provider 是普通 HTTP JSON 接口，不是 MCP。需要一个在它前面的 MCP Server，把上表工具映射成 MCP 工具、校验令牌，部署到 HTTPS 主机；
- **令牌签发**：确定签发方（并入 qtcloud-auth 或独立），`token-schema.json` 的 `docUrl` 随之落地；
- **主机地址**：`mcp.json` 的 `url` 与 `token-schema.json` 的 `docUrl` 都是占位，部署后填实际地址（远程 MCP 必须 HTTPS）；
- **图标**：现为占位图，换成正式标识；
- **版本字段**：`version` 与 `minWorkbuddyVersion` 未填，定稿时补。

## 提交路径

发布管理 → 连接器 → 目录打包提交审核 → 通过后转「待发布」→ 点发布上架 Connector 市场。上线后任何改动递增版本重新提审。审核口径约 7 个工作日，三道安全扫描；审核会核对「只申请业务所需最小权限」，未鉴权的执行类工具过不了。
