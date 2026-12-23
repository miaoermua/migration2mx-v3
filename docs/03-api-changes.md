# mx-core v2 → v3 接口变迁

> 对比范围：core `v12.9.5`（API v2）↔ core `v18.6.1`（API v3）
> v3 协议自 core `v13.0.0` 开始，`API_VERSION = 3`
> 依据：core 源码（tag 对照）+ 公开 v3 部署实测（`https://api.innei.in/v3`，该站网关剥掉了 `/api` 前缀，常规地址是 `/api/v3`）

---

## 1. 基础变化

| 项 | v2（core 12.x） | v3（core 18.x） |
| --- | --- | --- |
| 前缀 | `/api/v2` | `/api/v3`（v18 已无 `/api/v2`，实测 404） |
| 路由集合 | — | 原有资源路径全部保留（`/posts`、`/notes`、`/aggregate`、`/comments` … 路径不变） |
| 文档示例 | `{ data: [...], pagination }` / 裸对象 | `{ data, meta? }` |

---

## 2. 成功信封

v3：所有接口（包括原来返回裸对象/裸数组的）统一：

```jsonc
{ "data": <资源>, "meta": { /* 可选 */ } }
```

实测对照（v2 vs v3）：

| 接口 | v2 顶层 | v3 顶层 |
| --- | --- | --- |
| `GET /posts?page=1&size=1` | `{ data, pagination }` | `{ data, meta: { pagination: { page, size, total, total_pages }, view: "card" } }` |
| `GET /notes?page=1&size=1` | `{ data, pagination }` | `{ data, meta }` |
| `GET /says`、`GET /projects`、`GET /pages` | `{ data, pagination }` | `{ data, meta }` |
| `GET /aggregate` | 裸对象（`user`, `seo`, `url`, `comment_options`, `latest_note_id`, `ai`） | `{ data: { ...同上, captcha } }` |
| `GET /links/all` | `{ data: [...] }` | `{ data: [...] }`（同形） |
| `GET /links/audit` | 裸对象 `{ can }` | `{ data: { can } }` |
| `GET /aggregate/timeline` | `{ data: { posts, notes } }` | `{ data: { posts, notes } }`（同形） |
| `GET /posts/:id`、`GET /notes/latest` 等详情 | 裸对象 | `{ data: 对象, meta: { view: "detail", translation?, enrichments? } }` |
| `GET /comments/ref/:id` | `{ data, pagination, readers }` | `{ data, meta: { pagination } }` |
| `GET /search?keyword=&page=&size=` | `{ data, pagination }` | **`{ data: { data, pagination } }`（嵌套，内层仍是旧分页字段）** |

### 2.1 分页字段

- v3 `meta.pagination`：`{ page, size, total, total_pages }`
- v2：`{ current_page, total_page, total, size, has_next_page, has_prev_page }`
- v3 不再提供 `has_next_page` / `has_prev_page`，由 `page < total_pages` / `page > 1` 推算
- **例外**：`/search` 内层 pagination 仍是 v2 的 6 字段

### 2.2 `meta` 字段集合

`pagination`、`view`（`card` / `detail`）、`translation`、`interaction`（`is_liked` / `like_count` / `read_count`）、`enrichments`、`glossary`、`related`。

---

## 3. 错误体

```jsonc
// v2
{ "ok": 0, "code": 14000, "message": "..." }

// v3
{ "error": { "code": "NOTE_FORBIDDEN", "message": "...", "details": { /* 可选 */ } } }
```

实测：

```jsonc
// GET /notes/0 → 422
{ "error": { "code": "VALIDATION_FAILED", "message": "id: Invalid entity id",
  "details": { "errors": [{ "field": "id", "path": ["id"], "code": "custom", "message": "Invalid entity id" }],
               "issues": [{ "code": "custom", "path": ["id"], "message": "Invalid entity id" }] } } }

// 未知路由 → 404
{ "error": { "code": "HTTP_ERROR", "message": "Cannot GET /api/v3/app" } }
```

常用业务码对照：

| 场景 | v2 | v3 |
| --- | --- | --- |
| 日记密码保护 | 403 + `code: 14000` | 403 + `code: "NOTE_FORBIDDEN"` |
| 评论关闭 / 禁匿名 | 数字 code | `COMMENT_DISABLED` / `COMMENT_FORBIDDEN` |
| 友链申请关闭 | — | `LINK_APPLY_DISABLED` |
| 未登录 | — | `AUTH_NOT_LOGGED_IN` |
| 参数校验失败 | 422 + 明文 | 422 + `VALIDATION_FAILED`（message 仍是 `字段: 说明`） |

---

## 4. 参数与校验

- `sortBy` 白名单收敛：`posts` 实测只接受 `createdAt | modifiedAt | pinAt`（`publishedAt` 会 422）
- 新增可选查询参数 `view`（`card` / `detail`），响应 `meta.view` 会回显
- `aggregate` 的 `theme`、`lang` 参数沿用（`theme` 现在也是主题配置唯一入口）
- 其余请求体结构基本未变（如游客评论 `author / text / mail / url / isWhispers`）

---

## 5. 字段级差异（实测）

对比 `api.miaoer.net`（v2）与公开 v3 部署的同一接口：

- 文章列表：v3 多一个 `is_premium`（v2 没有），其余字段一致
- 笔记 / 一言 / 项目 / 页面：字段一致
- `aggregate.data`：v3 多 `captcha`（`{ provider, site_key, scenes }`）；`url.server_url` 变为 `/api/v3`
- 互动字段（点赞/阅读/已赞）与富集：v3 优先看 `meta.interaction` / `meta.enrichments`

---

## 6. 路由新增（v12.9.5 → v18.6.1）

### 6.1 主题 / 读者可用的

| 模块 | 新路由 |
| --- | --- |
| captcha | 配置随 `GET /aggregate` 下发 `captcha`；评论/友链申请支持 `x-captcha-token` |
| 评论 | `GET /comments/:id/thread`、`POST /comments/:id/report`、`POST /comments/:id/report-and-block`、`GET /comments/reader/me`、`GET /comments/tab-counts`、`GET /comments/author-activity`、`GET /comments/source-candidates`、`POST /comments/:id/moderation` |
| 正文 | `POST /articles/bodies` |
| 订阅 | `GET /subscribe/confirm` |
| Enrichment | `GET /enrichment/resolve`、`GET /enrichment/search/:provider`、`GET /enrichment/:provider/*path` |
| Readers | `GET /readers/:id`、`GET /readers/stats`、`PATCH /readers/:id/ban`、`PATCH /readers/:id/unban` |
| Membership | `POST /membership/checkout`、`POST /membership/article-checkout`、`GET /membership/article-purchases/:postId`、`GET /membership/archive`、`GET /membership/plans`、`GET /membership/config-status`、`GET /membership/status`、`GET /membership/members`、`POST /membership/apple/confirm`、`GET /membership/apple/account-token` 等 |
| AI | `GET /ai/tts/*`（voices、article/:id、ref/:id、grouped）、`POST /ai/tts/task`、`GET /ai/overview/article/:id`、`GET /ai/overview/grouped`、`GET /ai/image/models|presets`、`POST /ai/image/generate|draft-prompt`、`GET /ai/registry/models`、`POST /ai/summaries/task/translate` |
| Companion | `GET /companion/capabilities`、`/companion/devices`、`/companion/devices/:id`、`/companion/pairings`、`/companion/pairings/claim`、`/companion/presence`、`/companion/presence/public`、`POST /companion/presence/clear`、`POST /companion/recently` |
| 对象 / 文件 | `GET /objects/:type/*path`、`/objects/remote/list`、`/objects/remote/:id`、`/objects/references/:id`、`/objects/references/reconcile`；`GET /files/:type/*path`、`/files/remote/list`、`/files/remote/:id`、`/files/references/:id`、`/files/references/reconcile`、`/files/references/usage` |
| 推送 | `POST /notifications/push/activate` |
| Snippets | `GET /snippets/by-path`、`PUT /snippets/by-path`、`DELETE /snippets/by-path`、`POST /snippets/move` |

### 6.2 编辑器 / 管理 / 运维向

- 草稿：`/drafts/:id/checkpoints`、`/compact`、`/compact/preview`、`/crdt`、`/fields`、`/preview`、`/restore`、`/revisions`、`/undo`；`/drafts/batch-delete`、`/cleanup`、`/cleanup/preview`、`/compare/:leftId/:rightId`、`/context/:refType/:refId`、`/documents/:documentId/share`、`/new/:refType`、`/organize`、`/organize/preview`、`/revisions/:id`、`/shared/:token`、`/storage`
- 协同编辑：`/collab/documents/:documentId`（含 collaborators / crdt / invites）、`/collab/invites/:token/accept`
- 任务：`/tasks/`、`/tasks/:id`、`/tasks/:id/cancel`、`/tasks/:id/retry`、`/tasks/group/:id`；`/publish-jobs/`
- 聚合后台：`GET /aggregate/desk`、`GET /aggregate/dashboard`
- 其他：`/ai/agent/conversations/:id/title`、`/ai/agent/conversations/:id/review-state`、`/ai/providers/lobehub/*`、`/enrichment/admin/*`、`/content-migrations/markdown-to-lexical/dry-run`、`/recently/ref-candidates`、`/shorthand/ref-candidates`、`/webhooks/:id/test`、`/auth/review-demo`、`/device/web-handoff`

---

## 7. 路由移除 / 变更

- `/snippets/:reference/:name`、`/snippets/group`、`/snippets/group/:reference`、`/snippets/aggregate`（主题配置改走 `GET /aggregate?theme=`）
- `/ai/agent/chat`、`/ai/agent/conversations/:id/messages`、`/ai/tasks/:id/retry`、`/ai/tasks/group/:id`（并入 `/tasks/*`）
- `/cron-task/:id/retry`（由 `/tasks/*` 接管）
- `/drafts/:id/history/:version`、`/drafts/:id/restore/:version`、`/drafts/by-ref/:refType/:refId`、`/drafts/by-ref/:refType/new`（被新 `/drafts/*` 取代）
- `/enrichment/admin/screenshots`、`/enrichment/admin/screenshots/:enrichmentId`、`/enrichment/admin/screenshots/:enrichmentId/recapture`、`/enrichment/admin/screenshots/quota`（更名 `captures`）
- `/proxy/*` 改为 `/proxy/*path`（通配符语法变化）
- `shorthand` 相关命名改为 `recently`

---

## 8. 变更之外的「不变」

- 既有资源路径不变（`/posts`、`/notes`、`/pages`、`/says`、`/projects`、`/categories`、`/topics`、`/links`、`/comments`、`/search`、`/subscribe`、`/activity`、`/aggregate` 等）
- wire 层仍是 snake_case 字段
- 请求体字段基本不变
- 分页查询参数仍是 `page` / `size`（`/search` 的嵌套分页是协议特例）
