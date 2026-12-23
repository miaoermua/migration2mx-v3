# mx-core v3 功能亮点与使用方式

> 对比范围：core `v12.9.5`（API v2）→ core `v18.6.1`（API v3）
> v3 协议自 core `v13.0.0` 开始启用
> 规模：全量路由 263 → 375，新增模块 8 个（`article-body`、`captcha`、`companion`、`content-migration`、`content-usage`、`membership`、`publish`、`push`、`task`）
> 示例以 `https://<你的后端>/api/v3` 为前缀，`<...>` 为占位

---

## 1. 协议层新能力（所有接口都有）

### 1.1 统一响应信封与 `meta`

v3 所有成功响应统一为 `{ data, meta? }`，原先散落在实体字段/响应根上的附加信息收进 `meta`：

```jsonc
// GET /posts?page=1&size=1
{
  "data": [ /* 文章列表 */ ],
  "meta": {
    "pagination": { "page": 1, "size": 1, "total": 194, "total_pages": 194 },
    "view": "card"
  }
}
```

| `meta` 字段 | 说明 |
| --- | --- |
| `pagination` | 分页：`{ page, size, total, total_pages }` |
| `view` | 命名视图：`card`（列表）/ `detail`（详情） |
| `translation` | 多语言译文信息，如 `{ article: { is_translated, source_lang, target_lang, available_translations } }` |
| `interaction` | 互动状态：`{ is_liked, like_count, read_count }` |
| `enrichments` | 详情页富集信息（从响应根搬进 meta） |
| `glossary` | 术语表（标签翻译等） |
| `related` | 相关条目引用 |

> 使用建议：前端不要再从实体上找 `is_liked / read_count / enrichments`，从 `meta` 读。

### 1.2 统一错误体与错误码

```jsonc
{ "error": { "code": "NOTE_FORBIDDEN", "message": "Please do not peek at private notes", "details": { /* 可选 */ } } }
```

- `code` 是 `SCREAMING_SNAKE` 字符串枚举，不再是数字（例如日记密码保护从 `14000` 变成 `NOTE_FORBIDDEN`）
- 常见业务码：`NOTE_FORBIDDEN`（403）、`COMMENT_DISABLED`、`COMMENT_FORBIDDEN`、`LINK_APPLY_DISABLED`、`VALIDATION_FAILED`（422）、`AUTH_NOT_LOGGED_IN`、`HTTP_ERROR`（404 等）
- 422 校验失败时 `message` 仍是 `字段名: 说明` 形式，`details.errors[]` 有逐项明细

### 1.3 参数校验更严格

实测 `GET /posts?sortBy=publishedAt` 会返回 `VALIDATION_FAILED`：
`sortBy: Invalid option: expected one of "createdAt"|"modifiedAt"|"pinAt"`。
请在调用前核对排序字段白名单。

### 1.4 主题配置改走 aggregate 参数

```http
GET /api/v3/aggregate?theme=<主题名>            # 支持 "themeA|themeB" 多候选
GET /api/v3/aggregate?theme=<主题名>&lang=en-US  # 会叠加读取 theme/<主题名>.<lang>
```

- 返回里出现 `data.theme` 即主题配置对象；不带 `theme` 参数时没有这个键
- 旧的 `GET /api/v3/snippets/theme/:name` 在 v18 **已不存在**

---

## 2. 验证码（Turnstile）—— v3 重点新功能

新模块 `captcha`，用于保护两个游客场景：

| 场景 `scene` | 接口 |
| --- | --- |
| `friendLink` | `POST /links/audit`（友链申请） |
| `guestComment` | `POST /comments/guest/:id`、`POST /comments/guest/reply/:id` |

**读取配置**（与站点信息同一个请求）：

```jsonc
// GET /aggregate → data.captcha
{ "provider": "turnstile", "site_key": "0x4AAAAAA...", "scenes": ["friendLink", "guestComment"] }
```

**提交 token**：请求头 `x-captcha-token: <turnstile token>`。开启对应 scene 后不带 token 会被后端拒绝。

```bash
curl -X POST "$BASE/comments/guest/<refId>" \
  -H 'content-type: application/json' \
  -H 'x-captcha-token: <token>' \
  -d '{"author":"foo","text":"bar","mail":"foo@example.com"}'
```

提示：`@mx-space/api-client` 6.3.0 的 `guestComment / guestReply / applyLink` 已支持传 `{ captchaToken }`。

---

## 3. 评论增强

v18 新增的评论接口（部分面向 Reader 账号 / 管理）：

| 接口 | 用途 |
| --- | --- |
| `POST /comments/:id/report` | 举报评论 |
| `POST /comments/:id/report-and-block` | 举报并拉黑作者 |
| `GET /comments/:id/thread` | 某评论的上下文线程 |
| `GET /comments/reader/me` | 当前 reader 的评论相关状态 |
| `GET /comments/tab-counts` | 各分类计数（管理/聚合用） |
| `GET /comments/author-activity` | 作者活跃信息 |
| `GET /comments/source-candidates` | 来源候选（管理用） |
| `POST /comments/:id/moderation` | 审核操作（管理） |

游客评论仍走 `POST /comments/guest/:id` 与 `POST /comments/guest/reply/:id`，提交字段不变，支持验证码头。

---

## 4. 批量取正文

`POST /articles/bodies`（`article-body` 模块）：按 id 集合流式（NDJSON）返回文章正文，
可用于减少列表→详情的往返或做离线预取。响应为 `RawResponse`（`application/x-ndjson`）。
支持 `lang` 参数，并按权限/Reader 身份处理付费与访问控制。

---

## 5. Enrichment 公开接口

v13+ 富集系统上线，v18 的公开端点：

- `GET /enrichment/resolve`
- `GET /enrichment/search/:provider`
- `GET /enrichment/:provider/*path`
- 管理向：`/enrichment/admin/*`（captures、providers、refresh 等；旧 `screenshots` 已更名 `captures`）

详情响应里对应数据在 `meta.enrichments`。

---

## 6. 读者与会员（Membership）

- **Readers**：`GET /readers/:id`、`GET /readers/stats`、`PATCH /readers/:id/ban`、`PATCH /readers/:id/unban`（v12 只有 `/readers/` 列表与 owner 转让）
- **Membership**（新模块）：`GET /membership/plans`、`GET /membership/status`、`GET /membership/archive`、`POST /membership/checkout`、`POST /membership/article-checkout`、`GET /membership/article-purchases/:postId`、`GET /membership/config-status` 等

文章新增字段 `is_premium`（v2 无 / v3 有），可与会员/付费内容配合。

---

## 7. AI 新端点

- **TTS 朗读**：`GET /ai/tts/voices`、`GET /ai/tts/article/:id`、`GET /ai/tts/ref/:id`、`GET /ai/tts/grouped`、`POST /ai/tts/task`
- **Overview**：`GET /ai/overview/article/:id`、`GET /ai/overview/grouped`
- **Image**：`GET /ai/image/models`、`GET /ai/image/presets`、`POST /ai/image/generate`、`POST /ai/image/draft-prompt`
- `GET /ai/registry/models`
- `POST /ai/summaries/task/translate`

（部分端点需要登录/权限。）

---

## 8. Companion 与推送

- **Companion**：`GET /companion/capabilities`、`/companion/devices`、`/companion/pairings`、`/companion/presence/public`、`POST /companion/presence/clear`、`POST /companion/recently`
  - 旧的 `shorthand` 命名已改为 `recently`（`recently/ref-candidates` 等）
- **推送通知**：`POST /notifications/push/activate`
- **订阅确认**：`GET /subscribe/confirm`

---

## 9. 对象 / 文件引用

`content-usage` 新模块，公开可读：

- `GET /objects/:type/*path`、`GET /objects/remote/list`、`GET /objects/references/:id`
- `GET /files/:type/*path`、`GET /files/remote/list`、`GET /files/references/:id`

---

## 10. 其他值得知道的变化

- `aggregate.data.url` 里 `server_url` 会变成 `<origin>/api/v3`，`ws_url` 指向 WS 地址
- 帖子列表/详情字段与 v2 基本一致（实测 `posts/notes/says/projects/pages` 列表字段唯一差异是 `is_premium`）
- 后台/编辑器侧还有大量新东西：`/drafts/*` 重做、`/collab/*` 协同编辑（CRDT）、`/tasks/*` 取代 `/cron-task`、`/publish-jobs/*`、`aggregate/desk|dashboard` 等（主题一般用不到）
