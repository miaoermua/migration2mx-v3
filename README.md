# migration2mx-v3

Mix Space（mx-core）API **v2 → v3** 迁移资料合集。

> 对比基线：core `v12.9.5`（API v2）→ core `v18.6.1`（API v3）。
> v3 协议自 core `v13.0.0` 开始启用，路径前缀 `/api/v2` → `/api/v3`。
> 资料来自 core 源码 tag 对照 + 公开 v3 部署实测（`https://api.innei.in/v3`）。

## 文档目录

| 文档 | 内容 |
| --- | --- |
| [01 · Design 迁移指南](./docs/01-design-migration.md) | Folio（Design 主题）从 v2 迁移到 v3 的完整改动清单：配置、客户端、契约、适配器、仓库、主题配置、mock/测试、验收与风险评估 |
| [02 · v3 功能亮点](./docs/02-v3-features.md) | v3 新增能力与使用方式：统一信封与 `meta`、Turnstile 验证码、评论增强、批量正文、Enrichment、会员/读者、AI、Companion 等 |
| [03 · 接口变迁](./docs/03-api-changes.md) | 协议差异全表：响应信封、分页字段、错误体与错误码、字段级差异、路由新增/移除清单 |
| [04 · 部署变化](./docs/04-deployment-changes.md) | 运行时要求、Docker 镜像、环境变量、v18 升级流程、数据库迁移、主题侧部署自检 |
| [05 · 官方原版迁移文档](./docs/05-upstream-migrations.md) | Mix Space 官方 v12→v18 各版本升级指南镜像（`docs/upstream/`），含逐级升级路线 |

## 一句话速览

- **路径**：所有原有资源路由保留在 `/api/v3` 下，路径不变；v18 已没有 `/api/v2`（实测 404）。
- **信封**：成功统一 `{ data, meta? }`；分页搬进 `meta.pagination`（`page / size / total / total_pages`）；`/search` 是嵌套特例。
- **错误**：`{ error: { code, message, details } }`，错误码由数字换成字符串枚举（如 `NOTE_FORBIDDEN`）。
- **主题配置**：`/snippets/theme/:name` 下线，改走 `GET /aggregate?theme=<name>`。
- **新能力**：Turnstile 验证码（`aggregate.data.captcha` + `x-captcha-token`）、`meta.translation / interaction / enrichments / view`、评论举报、批量正文 `POST /articles/bodies`、会员/读者、AI TTS 等。
- **部署**：Node `>=26`、admin 源码内构建、`JWT_SECRET` ≥32 字符、`MX_ENCRYPT_KEY` 显式 64 位 hex、发布迁移 `node migrate.mjs` 先行、健康检查改 `/api/v3/ping`。

## 状态

- 调研完成，供迁移实施参考；未对线上 `api.miaoer.net`（仍运行 core 12.x / v2）做任何变更。
- 公开 v3 部署只验证了读接口，写接口（评论、友链申请、like、subscribe）需等后端升级后联调确认。
