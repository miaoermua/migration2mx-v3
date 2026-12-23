# mx-core v12 → v18 部署变化

> 对比范围：core `v12.9.5` ↔ core `v18.6.1`
> 面向运维/部署：运行时要求、Docker 镜像、环境变量、数据库迁移、API 地址、升级流程
> 说明：v12→v18 跨了多个大版本，本文只列「部署时会碰到」的变化，不追求实现细节全覆盖

---

## 1. 运行时要求

| 项 | v12 | v18 |
| --- | --- | --- |
| Node.js | `>=22` | **`>=26.0.0`**（Dockerfile 基础镜像 `node:24-alpine` → `node:26-alpine`） |
| PostgreSQL | 16+（不变） | 16+ |
| Redis | 7.x（compose 用 `redis:8-alpine`，不变） | 7.x |
| 包管理 | pnpm（Corepack） | pnpm（Corepack；Node 26 镜像不再内置 corepack，构建时 `npm i -g corepack@0.36.0`） |
| monorepo apps | `core`、`telemetry` | 新增 `admin`、`ios`、`push-relay-rs`（admin 从外部下载改为源码构建） |

---

## 2. API 地址与健康检查

- 线上 API 前缀：`/api/v2` → **`/api/v3`**
- 容器健康检查：`curl -f http://127.0.0.1:2333/api/v2/ping` → **`/api/v3/ping`**
- 反向代理 / 网关：
  - 如果之前把 `/api/v2` 转发或改写，需要改成 `/api/v3`（或统一透传 `/api/`）
  - `ALLOWED_ORIGINS`（CORS）配置方式不变
- 前端（如 Design/Folio）的 `MX_SERVER_URL` 仍只填 origin（不要带 `/api/v3`，由客户端自动拼）；`redirect` / feed 代理等直接连核心路由的配置不变
- `aggregate.data.url.server_url` 会变成 `<origin>/api/v3`；`ws_url` 单独给出 WS 地址

---

## 3. Docker 镜像变化

- **基础镜像**：`node:24-alpine` → **`node:26-alpine`**
- **Admin 面板不再运行时下载**：v12 构建时执行 `node apps/core/download-latest-admin-assets.js`；
  v18 改为在构建阶段执行 `pnpm --filter @mx-admin/admin run build`，把 `apps/admin/dist/*` 打进 `out/admin/`
- **运行时系统包变化**（runner 阶段）：
  - 移除：`chromium`、`nss`、`freetype`、`harfbuzz`、`ttf-freefont`、`font-noto-cjk`、`agent-browser`
  - 新增：`tini`、`ffmpeg`
- **额外安装的 Node 模块**：镜像里会额外 `npm i ws@8.23.1 undici@8.14.0 loro-crdt@1.19.1`（在 Vite bundle 之外直接加载）
- 新增 V8 编译缓存（`NODE_COMPILE_CACHE=/app/.compile-cache`），构建期预热
- `docker-compose.server.yml`：
  - `mx-core` / `mx-migrate` 都加上了 `runtime-safety`（`ulimits.core` 软硬设为 0、json-file 日志限制 10m × 3）
  - `mx-migrate` 仍然是一次性迁移容器，先于 `mx-core` 运行，任何迁移失败会阻止应用启动
  - 镜像版本建议**应用与迁移容器使用同一 tag**，不要用未审阅的 latest
- 发布包模式仍可用：下载 Release 解压后 `node index.js`（排障用 `node index.debug.js`）

---

## 4. 环境变量变化（重点）

### 4.1 新增 / 改名

| 变量 | 变化 |
| --- | --- |
| `MX_ENCRYPT_KEY` / `ENCRYPT_KEY` | v18 要求**显式 64 位十六进制密钥**，必须保留原值不要重新生成 |
| `ENCRYPT_ENABLE` / `MX_ENCRYPT_ENABLE` | 标记为废弃：老值 `true` 会被忽略；`false` 会导致启动失败，建议移除 |
| `ENCRYPT_ALGORITHM` / `--encrypt_algorithm` / YAML `encrypt_algorithm` | 已移除，出现即被拒绝（包括空字符串和旧默认值） |
| `JWT_SECRET` | v18 要求**至少 32 字符**；compose 里已是必填（`${JWT_SECRET:?…}`） |
| `MX_PUSH_RELAY_ORIGINS` | 新增，Push Relay 允许联系的 HTTPS origins（逗号分隔，可选） |
| `REDIS_CONNECTION_STRING` | 完整 Redis URI；支持 `rediss://` 走 TLS；`REDIS_CONNECTION` / `REDIS_URL` 作为别名 |
| `PG_URL` / `PG_CONNECTION_STRING` | 完整 PostgreSQL 连接串（命令行/诊断工具用） |

### 4.2 其它

- 部署前需要停止所有旧副本与后台写入（v18 的配置迁移是强一致切换，旧版本不能再写）
- `migrate` 与运行时需要共用同一套环境变量（Redis、`SNOWFLAKE_WORKER_ID`、`JWT_SECRET`、加密密钥等）
- 不要动不动 `FLUSHALL` Redis；升级后不需要清空 Redis 状态

---

## 5. 升级流程（v12/v17 → v18）

1. **备份**：数据库、`~/.mx-space` 数据目录/文件、原始字段密钥（`MX_ENCRYPT_KEY`）、原始 `JWT_SECRET`、归档恢复私钥
2. **准备环境**：
   - Node 26+ / 新镜像
   - 去掉 `ENCRYPT_ENABLE` / `ENCRYPT_ALGORITHM` 等旧开关
   - 设置 `MX_ENCRYPT_KEY`（64 位 hex，沿用原值）与 `JWT_SECRET`（≥32 字符）
3. **停写**：停止旧版本所有副本与后台任务
4. **跑迁移**（二选一）：
   - compose：起服务时自动先跑 `mx-migrate`（`node migrate.mjs`）
   - 手动：`pnpm -C apps/core migrate`（或 `docker compose run --rm --no-deps app node migrate.mjs`）
   - v18 还会执行配置规范化、密钥存储、AI 指标回填等一次性 app-data 迁移（`20261109-canonical-config`、`20261109-required-secret-storage` 等）
5. **诊断**（可选，只读）：
   - `pnpm -C apps/core upgrade:check --json` / `node upgrade.mjs check --json`
6. **短 JWT 轮换**（如果原 JWT < 32 字符）：
   - `pnpm -C apps/core upgrade:rotate-jwt --maintenance-confirmed --old-jwt-file <file> --new-jwt-file <file>`
   - 轮换会清空登录态，所有人需要重新登录
7. **启动新版本**：验证 API key 鉴权、OAuth、配置读取、AI 元数据等
8. **回滚注意**：代码回滚不会自动回滚 schema/data；回滚需要升级前的完整快照与原始密钥

> v18 需要从 v17.1.0 起步（更老版本如 v12 需要按版本一路升上来，旧版本先完成自己的迁移）。
> 官方 runbook：core 仓库 `docs/v18-preparation.md`。

---

## 6. 数据库迁移机制

- 架构没变：**schema 迁移是 release-phase 一次性步骤**，不在应用启动时自动执行；应用启动时会校验 schema 版本，不匹配就快速失败拒绝启动
- 迁移由 `mx-migrate` 容器 / `node migrate.mjs` 执行：先 drizzle schema 迁移，再 app-data 迁移
- 本地开发：`pnpm dev` 启动前自动跑 pending 迁移（`src/dev.ts`）
- 重要变化：v18 把「配置迁移」也纳入了发布迁移（`20261109-canonical-config`），运行期只接受规范 schema，未声明的字段会被拒绝；老配置行会被原子转换/清理，迁移日志会列出被删除的字段路径
- 字段加密固定为 AES-256-GCM，旧 ECB 数据在升级过程中兼容读取
- `mx-migrate` 必须拿到完整运行时环境（Redis、`SNOWFLAKE_WORKER_ID`、`JWT_SECRET` 等），否则会失败

---

## 7. 前端 / 主题侧部署注意

- 主题的 `API_PREFIX` / `API_VERSION` 要跟着换成 v3（Design 见 [01-design-migration.md](./01-design-migration.md)）
- 若后端还没升级到 v18，主题不要先切 v3（会 404）
- 主题通过 `/aggregate?theme=<name>` 读取主题配置（v18 已无 `/snippets/theme/:name`）
- 主题用到的 `GET /feed` 代理、`/api/*` route handlers 等不受 v3 前缀影响（仍按原路径）
- 后端 `server_url` / `ws_url` 改变后，确认主题的实时（realtime）连接仍指向正确地址

---

## 8. v12 → v18 分版本升级路线（官方迁移指南）

> 来源：<https://mx-space.js.org/docs/migrate/>（各版本单独一篇：v12-to-v13、v13-to-v14、v14-to-v15、v15-to-v16、v16-to-v17、v18-preparation）

**不能从 v12 一步跳到 v18**：v18 要求先到 v17.1.0（更早实例先按历史指南逐级升级）。
每一级流程基本一致：**备份 → 固定该版本镜像 tag → `docker compose up -d`（`mx-migrate` 自动跑迁移）→ 验证 → 再升下一级**。

| 升级步骤 | 是否动数据库 | 关键变化 |
| --- | --- | --- |
| **v12 → v13** | **不动 schema**（PostgreSQL，无 migration） | V3 API 契约切换：`/api/v2/*` → `/api/v3/*`，信封 `{ data, meta }`，字段统一 snake_case，named view（card/detail）；mx-admin 要同步升 v8；@mx-space/api-client 可升 v5（带 legacy adapter） |
| **v13 → v14** | 要（`mx-migrate` 自动跑迁移 0033 / 0035 / 0039 / 0040 / 0041 等） | 实时通道 **socket.io → 原生 WebSocket**（`/ws/web`、`/ws/admin`，消息 `{ v:1, event, payload?, id? }`），反代要转发 Upgrade；事件名点号化（`POST_CREATE` → `post.create`）；内容编辑改修订树（旧 draft/version 接口失效）；源码部署需 Node 22.12+ |
| **v14 → v15** | 发布前 `mx-migrate` | 最低运行时统一 **Node.js 26**（Node 22/24 不再支持；Node 26 无内置 corepack） |
| **v15 → v16** | 要（`0047_language_tag_bcp47`，无 down） | 语言标签统一 **BCP 47**：`zh`/`en`/`ja` → `zh-CN`/`en-US`/`ja-JP`；`jp`/`cn`/`english` 别名不再接受；`tw` 是阿坎语不能代替 `zh-TW` |
| **v16 → v17** | 要（`0048` 重建 `ai_agent_conversations`） | 清空旧 Agent 历史对话；Admin 与 Core 必须同版本 |
| **v17.1.0 → v18** | 要（`20261109-canonical-config`、`20261109-required-secret-storage`、AI 指标回填） | 强制加密：`MX_ENCRYPT_KEY`/`ENCRYPT_KEY` 显式 64 位 hex；`JWT_SECRET` ≥32 字符；删除 `ENCRYPT_ENABLE` / `ENCRYPT_ALGORITHM`；配置规范化迁移必须停旧副本后跑 `migrate`；可用 `upgrade:check` / `upgrade:rotate-jwt` |

要点：
- **v3 协议切换本身（v12→v13）不动数据库**，只是 wire 变化；但从 12 到 18 的路上会经过 v14/v16/v17/v18 的库迁移，Docker 下都由 `mx-migrate` 自动完成（不要删这个一次性服务；`mx-core` 会等它 `service_completed_successfully` 再启动）
- v18 的配置迁移是维护窗口操作：先停全部旧副本/写入者，迁移后旧版本不能再写回
- 每一级都可以单独验证 + 回退；回退涉及数据时用升级前快照和原密钥

---

## 9. 前端 / 主题侧新增注意：实时通道（v14）

如果主题/前端用到了实时功能（如 Design 的 `src/lib/realtime/client.ts` 使用 `socket.io-client`）：
**v14 起服务端已彻底移除 socket.io**，必须迁到原生 WebSocket：
- 公网路径 `/ws/web`、管理端 `/ws/admin`，消息信封 `{ v:1, event, payload?, id? }`
- 可用官方零依赖包 `@mx-space/ws-client@0.1.0`，或自己用原生 `WebSocket`
- 事件名改为点号命名（`post.create`、`note.create` 等），写错会被静默丢弃
- 反向代理要转发 WebSocket Upgrade（`/ws/`）

---

## 10. 升完后的自检清单

- [ ] `GET /api/v3/ping` 返回正常
- [ ] `GET /api/v3/aggregate` 返回 `{ data: { user, seo, url, comment_options, latest_note_id, ai, captcha } }`
- [ ] `GET /api/v3/aggregate?theme=<主题名>` 里有 `data.theme`
- [ ] 旧 `/api/v2/*` 已不可用（或网关不再转发）
- [ ] Admin 面板可正常打开（v18 镜像是源码内构建的版本）
- [ ] 旧 `ENCRYPT_*` 变量已清理，`JWT_SECRET` 长度 ≥32
- [ ] 日志里没有配置校验 / 解密相关报错
- [ ] Redis 未被清空、登录态/订阅/点赞等数据正常
