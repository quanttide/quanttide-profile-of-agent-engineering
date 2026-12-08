---
name: qtclass-learning
description: 在量潮课堂查课程与播放器数据、看排期与任务、把做过的任务回写进学习档案。触发场景：用户提到量潮课堂、课程、课时、播放器、排期、任务、学员、完成记录。
---

# 量潮课堂 · 课程与学习记录

量潮课堂把两边的内容聚在一处：课程云出课程与播放器契约（教什么），学习云出排期、任务与完成记录（学了什么）。一条学习记录的单位是 **学员 × 任务**，没有验收标准字段——播放器契约里的 `criteria` 是课程云的验收口径，用来判断这一步算不算做完，不是回写参数。

## 工具总览

| 工具 | 用途 | 对应接口 | 关键返回 |
|---|---|---|---|
| `list_courses` | 课程目录 | `GET /courses` | `courses[].id / name / desc / status` |
| `get_course_player` | 指定课程的播放器数据 | `GET /courses/{id}/player` | `pathSteps`、`segments`、每段 `criteria` |
| `get_default_player` | 首个已发布课程的播放器数据 | `GET /player-data` | 同上 |
| `list_schedules` / `get_schedule` | 排期（一次带回 `tasks`） | `GET /schedules`、`GET /schedules/{id}` | `id`、`title`、`tasks[]` |
| `list_tasks` / `get_task` | 任务 | `GET /tasks`、`GET /tasks/{id}` | `id`、`title`、`description` |
| `list_learners` / `get_learner` | 学员 | `GET /learners`、`GET /learners/{id}` | `user_id`、`schedule_id` |
| `list_completions` / `get_completion` | 完成记录 | `GET /completions`、`GET /completions/{id}` | `learner_id`、`task_id`、`status` |
| `submit_completion` | 建一条完成记录 | `POST /completions` | 含上游派发的记录 `id` |
| `update_completion` | 改状态 | `PUT /completions/{id}` | 更新后的记录 |

写过的任务要改状态用 `update_completion`，不要再 `submit_completion` 一次。

## 推荐工作流

1. `status` 为 `open` 的课才可学，`locked` 对应课程侧未发布，不要当成故障。
2. 打开播放器数据后按 `pathSteps` 顺序讲给学员；每段带 `caption`（这步要做什么）与 `chapter`（所属课时）。
3. 要回写时先 `get_schedule` 拿到该排期下的 `tasks`，确认用户说的是哪个任务；任务标题相近时把候选列出来让用户指。
4. 确认学员：`list_learners` 里按 `user_id` 对，拿不准就问，不要猜。
5. 回写调 `submit_completion`，传 `learner_id` 与 `task_id`，**`status` 必须显式传 `completed`** —— 省略时上游默认 `not_completed`。
6. 回写成功后把记录 `id` 复述给用户。

## 硬规则

- 回写单位是学员 × 任务，没有 `criterion_id` 参数。播放器契约的 `criteria` 只用来说明验收口径；服务端也不做标准白名单，传了 `criterion_id` 会被忽略。
- 上游不查重：同一个人同一个任务重复 `POST /completions` 会堆出多条记录。提交前先 `list_completions` 看有没有，有就改状态。
- `status` 只能是 `completed` / `not_completed`，其他值上游返回 400。缺 `learner_id` 报 `learner_id is required`，缺 `task_id` 报 `task_id is required`。
- 学员与令牌的关系：服务端不校验令牌、也不推导 `learner_id`。学员记录的 `user_id` 按设计应等于账号的 `sub`，所以填 `learner_id` 前先用 `list_learners` 找到 `user_id` 与本人一致的那条；对不上就问。但当前 `user_id` 是客户端自报的，这层核对只是习惯不是保险，别把“令牌会拦住我”当前提。
- `/progress` 与 `/proposals` 两个上游端点已在学习云重构中移除，当前是死链，不要调用，也不要向用户承诺进度上报与立项。
- 播放器里的过程判定（每步提示、分支选择）在客户端本地消费，不产生记录；只有任务完成才回写。
