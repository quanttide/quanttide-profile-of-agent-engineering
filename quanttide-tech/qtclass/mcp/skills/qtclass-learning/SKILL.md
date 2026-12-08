---
name: qtclass-learning
description: 在量潮课堂查课程与播放器数据、查看任务与排期、按验收标准回写完成情况。触发场景：用户提到量潮课堂、课程、课时、播放器、学习任务、排期、验收标准、完成回写。
---

# 量潮课堂 · 课程与学习记录

量潮课堂服务端把课程云的内容聚合成播放器契约下发，把学习云的记账接口透传上来。一条学习记录的产生路径只有一条：**看契约拿到标准 ID → 学员达成 → 回写一条完成记录**。标准（criterion）的定义面在课程云，学习云只按 `criterion_id` 记账，两边不建映射。

## 工具总览

| 工具 | 用途 | 对应接口 | 关键返回 |
|---|---|---|---|
| `list_courses` | 课程目录 | `GET /courses` | `courses[].id / name / desc / status` |
| `get_course_player` | 指定课程的播放器数据 | `GET /courses/{id}/player` | `pathSteps`、`segments`、每段 `criteria` |
| `get_default_player` | 首个已发布课程的播放器数据 | `GET /player-data` | 同上 |
| `list_tasks` / `get_task` | 学习任务 | `GET /tasks`、`GET /tasks/{id}` | 任务记录 |
| `create_task` | 建任务 | `POST /tasks` | 任务记录 |
| `list_schedules` / `get_schedule` | 排期 | `GET /schedules`、`GET /schedules/{id}` | 排期记录 |
| `list_learners` / `get_learner` | 学员 | `GET /learners`、`GET /learners/{id}` | 学员记录 |
| `submit_completion` | 回写一条完成记录 | `POST /completions` | 含服务端派发的记录 `id` |
| `update_completion` | 改一条完成记录 | `PUT /completions/{id}` | 更新后的记录 |

## 推荐工作流

1. `status` 为 `open` 的课才可学，`locked` 对应课程侧未发布，不要当成故障。
2. 打开播放器数据后，按 `pathSteps` 顺序讲给学员；每个片段带 `caption`（该步要做什么）与 `chapter`（所属课时）。
3. 回写前先从该片段的 `criteria` 数组取标准 ID —— 数组里是场景级与课时级标准合并去重后的结果，取哪一条由用户说要达成的那条定。
4. 调 `submit_completion`，只传 `criterion_id` 与 `status`（`completed` / `not_completed`）。一组标准达成时逐条提交，不要合并成一次。
5. 回写成功后把返回的记录 ID 复述给用户。

## 硬规则

- `criterion_id` 只能取自播放器契约下发过的 `criteria` 列表。服务端有白名单，伪造的 ID 返回 400 `unknown criterion_id`；遇到这个错不要换个 ID 重试，先回去 `get_course_player` 核对。
- 学员身份由令牌决定，`learner_id` 不要自己填也不要问用户要。令牌里是谁，记录就记到谁名下。
- 回写是幂等的：同一学员同一标准重复提交只翻状态、不堆新记录。所以「再提交一次」是安全的，「改状态」用 `update_completion`。
- 写操作必须带令牌，缺令牌返回 401。只读契约（课程、播放器）可以不认证，但不要因为读得通就认为写也能通。
- `/progress` 与 `/proposals` 两个上游端点已在学习云重构中移除，当前是死链，不要调用，也不要向用户承诺进度上报与立项。
- 播放器里的过程判定（每步提示、分支选择）在客户端本地消费，不产生记录；只有验收标准达成才回写。
