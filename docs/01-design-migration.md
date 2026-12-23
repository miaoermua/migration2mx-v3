# Design（Folio）迁移到 mx-core v3 指南

> 目标仓库：`miaoermua/design`（Folio 主题）
> 当前基线：Mix Space API v2（core 12.x），`API_PREFIX = '/api/v2'`
> 目标基线：Mix Space API v3（core 18.x，v3 协议自 core 13.0.0 起），`API_PREFIX = '/api/v3'`
> 状态：迁移方案调研完成，尚未动工

---

## 1. 总体判断

- 影响面集中在 **`src/lib/api` 这一层**（config / client / contracts / adapters / repositories / mock），
  外加 **`src/core/config/theme/repository.ts`**（主题配置取数）。
- 页面、组件、样式、业务 domain 基本不用动。
- 迁移的实质是 **协议迁移**，不是功能重写：
  1. 前缀 `/api/v2` → `/api/v3`
  2. 响应解包：v3 统一成 `{ data, meta? }`
  3. 分页字段：`pagination` → `meta.pagination: { page, size, total, total_pages }`
  4. 错误体：`{ ok: 0, code: 14000, message }` → `{ error: { code: "NOTE_FORBIDDEN", message, details? } }`
  5. 主题配置：`GET /snippets/theme/:name` 在 v18 已下线，改走 `GET /aggregate?theme=<name>`

> 线上 `api.miaoer.net` 目前仍是 v2（`/api/v2/aggregate` 200、`/api/v3/aggregate` 404）。
> 因此迁移有两种走法，见 §3。

---

## 2. 迁移策略（先拍板）

| 方案 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| **A. 硬切 v3** | `API_VERSION = 3`，只支持 v3 响应 | 最干净、改动少、可复用 SDK 6.3.0 默认行为 | 后端升级前无法联调；旧部署（core 12.x）直接 404 |
| **B. 双版本兼容** | 加 `MX_API_VERSION=2\|3`（默认 3 或按 env），契约层兼容 v2/v3 两套外壳与分页字段 | 后端没升级也能跑、可灰度 | 适配层要多一套兜底分支，测试翻倍 |

建议：
- 若只服务自家后端且会一起升级 → **A**。
- 若主题会发给别的站点（别人可能还跑 core 12.x）→ **B**，并且默认值要明确（建议默认 3，文档写清切换方式）。

下面按方案 A 给出全部改动点；方案 B 在 §5 说明兼容兜底怎么做。

---

## 3. 改动清单（按文件）

### 3.1 `src/lib/api/config.ts`

```diff
-export const API_VERSION = 2 as const
-export const API_PREFIX = '/api/v2'
+export const API_VERSION = 3 as const
+export const API_PREFIX = '/api/v3'
```

- 文件头注释同步更新（当前写着「只实现 Mix Space API v2（core v12.x），遇到 v3 后端应当报错」）。
- `getThemeName()` 等其余配置不变。
- README 里的 `MX_SERVER_URL` 说明保持「不要带 `/api/v2`」，改为不要带 `/api/v3`。

### 3.2 `src/lib/api/client/sdk.ts`

- endpoint 由 `getServerUrl() + API_PREFIX` 自动跟随，逻辑不用改。
- 三个 override 的注释是照 v2 写的，切 v3 后事实变化：
  - `transformResponse` 恒等：仍需保留（v3 线上 wire 仍是 snake_case，SDK 默认会 camelcaseKeys）。
  - `getDataFromResponse` 取 adapter 已解析的 data：v3 下拿到的是 `{ data, meta }` 信封，是否继续在 `http.ts` 解包取决于 §3.3 的选择。
  - `customThrowResponseError` 直接抛原始响应：v3 下错误体变成 `{ error: { code, message } }`，SDK 默认解析器反而对了；**但保险起见先保留 override**，等真实响应回归过后再决定是否删掉。
- 注释里的 `@mx-space/api-client@6.0.0` 更新到实际版本（当前仓库已锁 `6.3.0`）。

### 3.3 `src/lib/api/client/http.ts`

需要改三块：

1. **解信封策略**（二选一）
   - **方案 A1（推荐）**：`requestV2` / `postV2` 里统一把 v3 信封拆开——成功 body 为 `{ data, meta? }` 时返回 `data`，同时把 `meta` 透出（例如新增 `requestV3<T>` 返回 `{ data, meta }`，保留 `requestV2` 兼容旧调用点）。
   - 方案 A2：保持原样，各 adapters/repositories 各自解 `body.data`。改动面更大、容易漏。
2. **错误体解析** `parseErrorBody`：
   - v3：`{ error: { code: string, message: string, details?: unknown } }`
   - 兼容期间可保留对旧平铺 `{ ok: 0, code, message }` 的读取（先 v3 后 v2）
   - `PasswordRequiredError` 判别：`status === 403 && code === 'NOTE_FORBIDDEN'`（旧 `14000` 数字可同时兼容）
   - 422 转 404 的 `INVALID_ENTITY_ID` 正则继续可用：实测 v3 的 `message` 仍是 `id: Invalid entity id` / `nid: ...` 这种 `字段: 说明` 格式
   - 其余错误码按字符串透传给 `ApiError.code`（类型已经是 `number | string | null`，不用改）
3. 文档注释里的 `/api/v2` 字样改为 `/api/v3`。

### 3.4 契约 `src/lib/api/contracts/v2/*`

15 个文件，建议二选一（改名成 `contracts/v3` 更清晰，但 diff 会很大；只改内容不动目录也可以）：

- `common.ts`
  - 新增：`V3Pagination = { page: number; size: number; total: number; total_pages: number }`
  - 新增：`V3Meta = { pagination?: V3Pagination; view?: string; translation?: unknown; interaction?: unknown; enrichments?: unknown; glossary?: unknown; related?: unknown }`
  - 新增：`V3Envelope<T> = { data: T; meta?: V3Meta }`
  - 新增：`V3ErrorBody = { error: { code: string; message?: string; details?: unknown } }`
  - 保留 `V2Pagination` / `V2ErrorBody` 仅当需要双版本兼容
- 所有分页型响应（`V2Paginated<T>` 等）：`{ data: T[]; pagination: V2Pagination }` → `{ data: T[]; meta?: { pagination?: V3Pagination } }`
- 所有裸对象型响应（post / note / page / project / say / link / aggregate / timeline / activity 等）：外面套 `{ data: ... }`
- `site.ts`：`V2Aggregate` 字段以实测为准（v3 多一个可选的 `captcha`，`theme` 由 `?theme=` 查询参数触发返回）
- `comment.ts` / `content.ts` / `taxonomy.ts` / `activity.ts` / `ai.ts` 等逐一核对响应形状
- **特例 `/search`**：v3 仍是嵌套的 `{ data: { data: items[], pagination: 旧6字段 } }`，不要跟着其它接口一起改

### 3.5 适配器 `src/lib/api/adapters/*`

- `common.ts`
  - `toPagination`：优先读 `page / total_pages`，`hasNext = page < total_pages`、`hasPrev = page > 1`；保留旧 `current_page / total_page / has_next_page` 兜底（双版本兼容用）
  - `toPageResult`：对 v3 从 `meta.pagination` 取分页（或接收拆好的 `{ data, meta }`）
  - `unwrapListBody`：`{ data: [] }` 在 v3 数组接口上仍成立，基本不用动
- `site.ts`：`toSiteIdentity` 接收解包后的 aggregate 对象；`toTimeline` 形状不变（仍是 `{ data: { posts, notes } }`）
- `enrichment.ts`：v3 富集信息在 `meta.enrichments`（不再是响应根），保留根兜底
- `article.ts` / `diary.ts` / `comment.ts` / `taxonomy.ts`：核对 `is_liked / like_count / read_count` 等是否要从 `meta.interaction` 读
- `readField(snake, camel)` 双读逻辑不用改（v3 wire 仍是 snake_case）

### 3.6 仓库 `src/lib/api/repositories/*`（46 处调用，29 个接口）

| 文件 | v3 下要注意的点 |
| --- | --- |
| `site.ts` | `/aggregate` 返回变成 `{ data: {...} }`；`/links/all` 同形；`GET /links/audit` 由裸 `{can}` 变成 `{ data: { can } }`；`POST /links/audit` 成功体是 `{ data: { ok: true } }` |
| `comments.ts` | `listComments` 的分页改读 `meta.pagination`，`hasNext` 用 `page < total_pages` 推算；`getCommentOptions` 从 `/aggregate` 解 `data` 再读 `comment_options` |
| `search.ts` | 响应变成 `{ data: { data, pagination } }`，注意内层 pagination 仍是旧字段 |
| `projects.ts` / `says.ts` | `raw.pagination` → `meta.pagination`，字段名换成 `page/total_pages` |
| `posts.ts` / `notes.ts` | 列表分页与 `hasNext` 循环（notes 扫最新、posts 置顶扫描）；`sortBy` 白名单：只能 `createdAt / modifiedAt / pinAt`，不能再传 `publishedAt` |
| `taxonomy.ts` / `topics.ts` / `pages.ts` | 分页字段与 chunk 扫描循环 |
| `activity.ts` / `interactions.ts` / `ai.ts` / `comment.ts` | 响应外层多 `data`，逐条确认 |

### 3.7 主题配置 `src/core/config/theme/repository.ts`（**最容易漏**）

- 现在：`requestV2('/snippets/theme/' + name)`（`THEME_REFERENCE = 'theme'`）
- v18 已没有 `GET /snippets/:reference/:name` 路由（snippet controller 只剩 `/`、`/by-path`、`/:id`，且前两个要 Auth）
- 改为：`GET /aggregate?theme=<name>`（可带 `lang`，core 会叠加 `theme/<name>.<lang>`），取 `data.theme`
- 状态映射要重新定义：
  - `ok`：`data.theme` 是对象
  - `missing`：请求成功但响应里没有 `theme` 字段（部署方没配主题）
  - `forbidden` 语义基本消失（private snippet 不走这条路；可检查是否还有别的触发条件）
  - `unavailable` / `invalid` 照旧
- 注意缓存：aggregate 原 revalidate 600s，开发模式 0；主题配置需要同样处理（或者独立缓存 tag）

### 3.8 实时通道（如果后端升到 v14+）

core v14 已移除 socket.io，实时通道改为原生 WebSocket（`/ws/web`、`/ws/admin`，事件名点号化）。
Design 现在 `src/lib/realtime/client.ts` 用的是 `socket.io-client` 4.x + `/socket.io` + namespace 方式，
**只要目标后端是 v14 及以上就必须同时迁移实时层**（可用 `@mx-space/ws-client` 或原生 `WebSocket`），
否则前端页面能开但实时连接（在线人数、评论/动态推送等）会连不上。详见 [04-deployment-changes.md §9](./04-deployment-changes.md#9-前端--主题侧新增注意实时通道v14)。

### 3.9 Mock / 测试 / 文档

- `src/lib/api/mock/fixtures.ts`、`handlers.ts`
  - mock 响应统一改为 v3 形状：`{ data, meta: { pagination } }`、错误 `{ error: { code, message } }`
  - `/snippets/theme/:name` mock 改为 `/aggregate?theme=` 分支
- `tests/`（121 个测试文件；已知受影响的至少 8 个）：
  - `tests/sdk-adapter.test.ts`（断言 endpoint 是 `/api/v2`）
  - `tests/sdk-integration.test.ts`
  - `tests/realtime-ssr.test.ts`（剥 `/api/v2` 前缀）
  - `tests/feed-proxy.test.ts`
  - `tests/content-language.test.ts`
  - `tests/article-index.test.ts`
  - `tests/article-list-truncate.test.ts`
  - `tests/design-color-system.test.ts`（含 v2 关键词）
- 文档：`README.md`（第 7 行、第 39 行）、`docs/FEATURE.md`（第 45、384 行）、`docs/MARKDOWN-STYLE.md:200`、各文件头注释

---

## 4. 可选：切 v3 后可顺手接的新能力

见 [02-v3-features.md](./02-v3-features.md)，与 Design 最相关的是：

1. **Turnstile 验证码**：`aggregate.data.captcha` + 评论/友链申请请求头 `x-captcha-token`
2. **`meta.interaction`**：点赞/阅读/已赞状态
3. **`meta.translation`**：多语言译文可用信息
4. **评论举报**等新评论接口

---

## 5. 方案 B：双版本兼容兜底做法

如果需要同时支持 v2 与 v3 部署：

- `config.ts`：`API_VERSION = Number(process.env.MX_API_VERSION ?? 3)`，`API_PREFIX = '/api/v' + API_VERSION`
- `http.ts`：
  - 解包判断：先看 `body.meta` / `body.data` 是否是信封；v2 的 `{ data, pagination }` 与 v3 的 `{ data, meta }` 用「有 `meta` 或没有 `pagination` 键」区分
  - 错误体：先读 `body.error.code/message`，没有则读 `body.code/message`
  - `NOTE_FORBIDDEN` 同时接受 `'NOTE_FORBIDDEN'` 与 `14000`
- `common.ts toPagination`：`page ?? current_page`、`total_pages ?? total_page`、`hasNext ?? (page < total_pages)`
- 主题配置：v2 调 `/snippets/theme/:name`，v3 调 `/aggregate?theme=`（按版本分支）
- 测试需要覆盖两套信封样例

---

## 6. 验收

1. `pnpm typecheck`
2. `pnpm lint`
3. `pnpm vitest run`（全量）
4. `pnpm build`
5. 真实 v3 只读冒烟（可拿公开部署如 `https://api.innei.in/v3` 试，注意其网关前缀被剥，常规是 `/api/v3`）：
   - `GET /aggregate?theme=<name>`
   - `GET /posts?page=1&size=1`
   - `GET /notes?page=1&size=1`
   - `GET /notes/0`（错误体：`VALIDATION_FAILED` + `id: Invalid entity id`）
   - `GET /aggregate/timeline?year=YYYY`
   - `GET /comments/ref/:id?page=1&size=1`
   - `GET /search?keyword=xx&page=1&size=1`
   - `GET /links/all`、`GET /links/audit`
6. 写接口（评论、友链申请、like、subscribe）等自家后端升 v18 后再联调。

---

## 7. 风险与未确认点

- 线上 `api.miaoer.net` 还是 v2，真实联调必须等后端升级；公开 v3 部署只验证了读接口。
- `/search` 是协议特例，别一起改。
- v18 主题配置走 `aggregate?theme=` 的缓存语义 / `lang` 叠加是否与旧 snippet 一致，需联调确认。
- SDK 6.3.0 默认行为已按 v3 信封写，切 v3 后可以精简 `sdk.ts` 的 override，但要等真实响应回归后再删。
- `sortBy` 白名单、分页 size 上限等参数校验收紧，需要逐个排查现有调用点。
