# 官方原版迁移文档（v12 → v18）

> 来源：[mx-space.js.org/docs/migrate](https://mx-space.js.org/docs/migrate/)
> 说明：此目录收录 Mix Space 官方对 v12 → v18 各版本升级说明的镜像整理，方便离线查阅与对照；权威版本以官网为准。

## 升级路线

**不能从 v12 一步跳到 v18**，需按版本逐级升级（v18 要求先到 v17.1.0）：

| 步骤 | 官方文档 | 要点 |
| --- | --- | --- |
| v12 → v13 | [v12-to-v13.md](./upstream/v12-to-v13.md) | V3 API 契约切换：`/api/v3/*`、`{ data, meta }`、snake_case、named view；**不动数据库**；mx-admin v8、api-client v5 |
| v13 → v14 | [v13-to-v14.md](./upstream/v13-to-v14.md) | socket.io → 原生 WebSocket（`/ws/web`、`/ws/admin`）；事件名点号化；内容修订树；schema 迁移 |
| v14 → v15 | [v14-to-v15.md](./upstream/v14-to-v15.md) | 最低运行时统一到 Node.js 26 |
| v15 → v16 | [v15-to-v16.md](./upstream/v15-to-v16.md) | 语言标签统一 BCP 47（`0047_language_tag_bcp47`） |
| v16 → v17 | [v16-to-v17.md](./upstream/v16-to-v17.md) | 服务端 Agent 会话；重建 `ai_agent_conversations`（清空旧对话） |
| v17 → v18 | [v18-preparation.md](./upstream/v18-preparation.md) | 强制加密（hex64 字段密钥、JWT ≥32）、规范配置迁移、密钥存储回填、AI 指标回填 |

每一级的通用流程：**备份 → 固定目标版本镜像/编排 → 跑发布前 `mx-migrate` → 验证（`/api/v3/ping`、后台登录等）→ 再升下一级**。
Docker Compose 下 `mx-migrate` 是一次性服务，`mx-core` 会等它成功退出后才启动。

## 相关链接

- 迁移总览：<https://mx-space.js.org/docs/migrate/>
- v17 → v18：<https://mx-space.js.org/docs/migrate/v18-preparation>
- v16 → v17：<https://mx-space.js.org/docs/migrate/v16-to-v17>
- v15 → v16：<https://mx-space.js.org/docs/migrate/v15-to-v16>
- v14 → v15：<https://mx-space.js.org/docs/migrate/v14-to-v15>
- v13 → v14：<https://mx-space.js.org/docs/migrate/v13-to-v14>
- v12 → v13：<https://mx-space.js.org/docs/migrate/v12-to-v13>
