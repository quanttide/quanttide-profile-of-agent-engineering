# 量潮数据 · WorkBuddy 连接器

qtdata 接入 WorkBuddy 的连接器资产包，按开放平台 MCP + `token` 认证方案写。工具一一对应 provider 服务的 HTTP 路由，未新增语义。

| 文件 | 内容 |
|:--|:--|
| `connector-meta.json` | 目录元数据：名称、描述、示例、`source`、`auth_mode` |
| `mcp.json` | 远程 MCP 连接参数，`Authorization: Bearer ${QTDATA_TOKEN}` 注入 |
| `token-schema.json` | 用户填令牌的表单 |
| `icon.svg` | 图标（占位，替换为正式标识） |
| `skills/qtdata-pipeline/SKILL.md` | 教 Agent 认蓝图、交输入、看作业，含六条硬规则 |

## 名字与后端

对外名是「量潮数据」（qtdata）。工具对应的服务代码在 `qtcloud-data` 仓的 `src/provider`——那是量潮数据云，与量潮数据不是同一个东西：量潮数据是接数据处理订单的业务平台（看板、交付、客户协作），量潮数据云是数据工程平台（蓝图、流水线、作业）。

本包把 provider 那套能力挂在量潮数据名下。若判定这套能力应当以量潮数据云对外，目录、`source` 与名称要一起改，不能只改一处。

## 认证

`auth_mode` 取 `token`：公开上线的前提。签发方是 qtcloud-auth，与量潮课堂同一套账号，不独立签发——客户身份本来就在 auth 的账号表里，独立签发会让同一个人在两个连接器里是两个身份，作业归属、计费主体、撤销面各一套。

长期令牌（PAT）已上线（provider v0.1.0-beta.4），带 `qtpat_` 前缀，经网关 `https://api.quanttide.com/qtcloud-auth` 可达：

| 接口 | 作用 |
|:--|:--|
| `POST /tokens` | 建令牌，body `{"name","expires_in_days"}`，明文只返回一次；`expires_in_days` 不传或传 0 = 不过期，上限 3650 天（超了 400） |
| `GET /tokens` | 列本人令牌，无明文、无哈希 |
| `DELETE /tokens/{id}` | 撤销，即时生效（每次校验查库，不靠过期） |

申请入口是账号中心的「访问令牌」页，即 `https://lite.auth.cloud.quanttide.com/tokens`。该页深链直开会 404（CDN 没配 404 回落，全站已知问题），所以 `token-schema.json` 的 `docUrl` 指根域，文案写「登录后点『访问令牌』」。

provider 侧至今无鉴权：九条路由全裸，`customer_id` 只是请求体字段，只校验非空（`internal/api/handler.go:66`、`:80`）。所以这条必须落在前置的 MCP Server 上，不能指望 provider。

### 账号标识与客户号

令牌校验调 `/userinfo`，能当标识用的只有 `sub`（UUID 主键，创建时生成，改不了），它在 JWT claims 与 `/userinfo` 里是同一个值。其余四个字段都可靠地被改过：`username`（`PUT /admin/users/{login}/username`）、`email`（`PUT /admin/users/{login}/email`）、`phone`（自主换号）、`nickname`（自主改昵称）——不要拿它们当键。`/userinfo` 的 `updated_at` 实际返回的是账号创建时间，不能当「最后更新时间」用。

`sub` 是「谁在操作」，`customer_id` 是「为谁干活」，两者不等价：auth 里没有客户实体，一个人替三家客户做事时 `sub` 顶不了 `customer_id`。本包的口径是：请求里仍带 `customer_id`，MCP Server 用 qtdata 侧的「`sub` 可代表哪些客户」授权表校验代表权，**不裸信请求体**；作业记录目前没有发起人字段，审计由 MCP Server 写日志承担。

PAT 的 `scope` 只有 `pat` 一个值，含义是「长期令牌而非网页登录态」，不按连接器细分；越权判定是业务语义，归 MCP Server，不往 auth 搬。撤销不缓存：MCP Server 每请求都校验，不设短缓存。

校验失败分三种，提示不能合并：

| HTTP | `error` | 含义 | MCP Server 该怎么答 |
|:--|:--|:--|:--|
| 401 | `invalid_token` | 不存在 / 格式不对 | 令牌无效，去账号中心重建 |
| 401 | `token_revoked` | 查到且已撤销 | 令牌已被撤销，重建 |
| 401 | `token_expired` | 查到且已过期 | 令牌过期，重建 |
| 403 | — | 令牌有效但无权代表这个客户 | 由 MCP Server 自己回，auth 不管这层 |

员工与外部客户不在 auth 区分：`/userinfo` 的 `role` 只会是 `admin`（运维管理员）或空，不建「客户」这个维度。员工的认定与客户代表权一起放 qtdata 侧的授权表，不在 auth 加 `role=staff`——那是第二份名单，人工量一样。

## 提交前待补

- **MCP Server**：provider 是普通 HTTP JSON 接口，不是 MCP。需要一个在它前面的 MCP Server，把上表工具映射成 MCP 工具、校验令牌（每请求调一次 `/userinfo`，不缓存），并按 `sub` → 客户授权表校验 `customer_id` 的代表权、拒绝裸信请求体，部署到 HTTPS 主机；
- **客户授权表**：`sub` 可代表哪些客户，得在 qtdata 侧建一份可维护的表（auth 不持有客户实体，无法代劳）；
- **审计**：作业记录没有发起人字段，调用者是谁只能由 MCP Server 写日志留底；
- **主机地址**：`mcp.json` 的 `url` 是占位，部署后填实际地址（远程 MCP 必须 HTTPS）；
- **图标**：现为占位图，换成正式标识；
- **版本字段**：`version` 与 `minWorkbuddyVersion` 未填，定稿时补。

## 提交路径

发布管理 → 连接器 → 目录打包提交审核 → 通过后转「待发布」→ 点发布上架 Connector 市场。上线后任何改动递增版本重新提审。审核口径约 7 个工作日，三道安全扫描；审核会核对「只申请业务所需最小权限」，未鉴权的执行类工具过不了。
