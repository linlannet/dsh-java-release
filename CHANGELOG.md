# 版本变更日志

> 本文件记录 `dsh-java-release` 各次发版的变更。功能内容对应 `dsh-java` 仓库的版本基线，
> 打包动作对应本仓库 `scripts/package-*.sh` 将 `../dsh-java`、`../dsh-java-plugins` 构件组装为 `dist/` 运行目录的过程。

## 版本号：0.3.0

- 更新日期：2026-12-23
- 基线构件：`dsh-java` 0.3.0 exec 构件与 `dsh-java-plugins` 0.3.0 插件构件（对标参考源 `dsh-v0.3.0-rc.4`，`9e7a095561`）
- 详情：`../dsh-java/docs/0.3.0/`（spec / design / tasks / collaboration）与 `../dsh-rust/docs/0.3.0/`

### 新增 / 变更

- **版本联动（六仓统一 0.2.3 → 0.3.0）**：`package.sh` 默认版本与示例改为 `0.3.0`；`dsh-java-app.jar`、`apps/*-app.jar`、`plugins/*-plugin.jar` 与 `plugins/sample-tools-plugin.jar` 重建并更新为 0.3.0 构件
- **内核对齐（dsh-java 4 项）**：Session fork 仅基于已存储事件（`INVALID_BOUNDARY` / `SESSION_FORK_PREFIX_NOT_PERSISTED` / `SESSION_FORK_PREFIX_MISMATCH`）、阻塞式提问超时（`BAD_TIMEOUT`/`ASK_TIMED_OUT`、`timeoutMs`、hold/watch、迟到拒绝）、PTC `disableNodeApi`、默认 `behavior:progress-updates` 进度更新提示段
- **跨仓协同**：与 dsh-rust 0.3.0（提问超时、进度更新提示）完成对账与双运行时冒烟；契约版本保持 `1.0.0`，既有端点/DTO/SSE 未变

### 验证

- `dsh-java` 全量 `mvn clean install`（测试全绿）产出 `dsh-java-app-0.3.0-exec.jar`；`dsh-java-plugins` 全量 `mvn clean package` 产出四个 plugin/app 0.3.0 构件；`./package.sh` 收集校验通过

## 版本号：0.2.3

- 更新日期：2026-12-12
- 基线构件：`dsh-java` 0.2.3 exec 构件（对标参考源 `dsh-v0.2.3-alpha.4`，`da0d984253`）
- 详情：`../dsh-java/docs/spec/0.2.3/release-v0.2.3-development-notes.md`

### 新增

- **平台能力对齐（alpha.2 → alpha.4）**：
  - 统一错误体系 `HarnessError`/`ToolArgsError`/`TerminalError`，保留 `error.name`/`error.code` 结构化失败；新增 `CUA_*`、`BROWSER_*`、`WORKTREE_NOT_GIT_REPO`、`RALPH_LOOP_*`、`HOOK_BLOCKED`、`MCP_RECONNECT_EXHAUSTED`、`CLEANUP_FAILED` 等错误码。
  - 新增 `WorktreeArchiveCleaner` 归档清理、`EnterWorktreeTool` 正式工具、`WorkspaceWritePolicy` 写入边界、`RuntimeContextSnapshot` 快照、`SessionStatus/ReadState/ReadingRegistry` 运行与阅读状态、`CompactionSummaryProjection` 压缩摘要投影与 `SessionHandle` 冷会话只读访问。
  - Office 工具化：`document_render`/`document_convert`/`document_recalculate`，`OfficeSkill` 收敛为单技能；`CuaTool`/`CuaRunCodeTool`、`PtcProgramOutput.inspect(...)`；`ActionCardParser` 解析 `action-card` 代码块。
  - 插件 bundle 更新（`PluginBundleInfo`/`PluginBundleUpdateService`）与基础 bundle 的 `upstream-skills` 固定元数据；LLM 重试策略与错误分类。
- **连接器套件（Connector）**：
  - 领域层新增 `ConnectorAccountRegistry`/`ConnectorAccountService`/`IConnectorAccountPort`/`IConnectorTokenCache`/`ConnectorAssessmentCatalog`；REST `/api/harness/connectors/*` 提供评估目录、账号状态、connect/OAuth 回调/disconnect/refresh，只交换状态与回调参数，不交换令牌。
  - Provider 插件 `dsh-connector-providers`：飞书/企业微信/钉钉常驻注册，Notion/Linear 按凭据注册；Notion 支持远端吊销、Linear 仅本地清理；统一 AES-GCM 加密令牌缓存；评估目录覆盖 7 个连接器。
  - Notion/Linear 补齐 OAuth2 `refresh_token` 续期（含轮换与明确 `REFRESH_UNSUPPORTED`）；`ConnectorMcpBridge` 在账号 CONNECTED 时以 Bearer 令牌连接 hosted MCP server（`mcp.notion.com` / `mcp.linear.app`），把远端工具注册进共享工具目录，断开/过期/失败时撤销，启动时恢复。令牌不进入状态 DTO、日志或 SSE 事件。
- **移动端与设备凭据**：企业身份 `EmisIdentityDTO`；小程序登录 `IMiniAppApi`；`IDeviceApi` 新增移动访问开关，设备 DTO 统一 `*DTO` 后缀；设备凭据聚合仅保存 Token 的 SHA-256 摘要。
- **alpha.4 增量**：`SessionForkService` 新增 inclusive event seq fork 重载（父前缀取序号 ≤ seq 的事件）；`ToolEnvironmentSupport` 与 `ToolDefinition.environmentMode()`（触本机内置工具显式 BOUND，纯目录元数据）；压缩摘要交接提示保留未决工具调用、续跑锚点与上下文边界；`ToolDeclarationGuard` 跳过 `__proto__`/`constructor`/`prototype` 工具声明。

### 变更 / 优化

- 工具目录声明与模型可见 `ToolSchema` 解耦：environmentMode 只进目录，注册/执行行为零变化。
- 连接器账号状态变更以监听器通知桥接器，单个监听器异常隔离，不影响账号操作。
- 设计文件版本化归档：已移除插件留存的 15 份 design/spec/tasks 拷贝至 `../dsh-java/docs/spec/0.2.0|0.2.2/codeartsdoer/` 保留。

### 修复

- 请求头工具声明反序列化与目录解析的原型键污染风险：`ToolDeclarationGuard` 统一过滤并记审计日志。
- Notion/Linear 令牌到期无刷新：补齐 refresh_token 流程，避免过期后只能重新授权。
- MCP 工具在连接器重启/重新授权后缺失：桥接器按账号状态恢复与幂等注册。

### 工程 / 打包

- `../dsh-java` 全量 `mvn clean package` BUILD SUCCESS，12 个 reactor 模块全绿，2290 个测试（0 failure / 0 error / 3 skipped），产物 `dsh-java-app-0.2.3-exec.jar`（79M）。
- 未新增 Maven 模块、第三方依赖或数据库表；状态持久化、移动端/多实例共享等 14 项仍为明确延期项。
- 打包动作沿用 `scripts/package-*.sh`：从 `../dsh-java`、`../dsh-java-plugins` 收集 0.2.3 exec 构件重建 `dist/` 运行目录，`dist/dsh-java-app.jar` 与根目录缓存同步。

## 版本号：0.2.2

- 更新日期：2026-11-06
- 基线构件：`dsh-java` 0.2.2 exec 构件
- 自 `0.2.1` 起共变更 297 个文件（约 +50k / -1.1k 行），含大量新增单测。

### 新增

- **数字人（Digital Human）与多 Agent 协同**：
  - 新增 6 张协同表 `digital_human`、`collaboration_room`、`room_participant`、`collaboration_task`、`collaboration_artifact`、`room_event`，修复此前仅有 DAO 引用、缺建表语句导致运行期 `table doesn't exist` 的问题。
  - `CollaborationService` / `PlannerService` / `RemoteAgentGateway` 改造，支持多 Agent 编排与远端 Agent 调度。
- **飞书（Feishu / Lark）Bot 集成**：
  - 新增 `feishu_bot` 表，持久化飞书长连接 Bot 配置与启停状态（`app_secret` 不落库，仅存 `secret_ref` 凭据引用键）。
  - `dsh-java-trigger` 新增 `BotController`（`/api/harness/bots` 提供增删改查、配对、启停、测试接口），以及 `FeishuInboundConfig`、`ApiKeyAuthInterceptor`。
  - 飞书消息 / 配对 / 长连接 WS 网关接入，扩展 Bot 支持范围。
- **技能（Skills）配置与调用**：新增 `skills/` 目录（如 `baidu-ai-search`），打包时随 `dist/` 分发至 `skills/`。
- **平台能力对齐**：对齐参考源 `v0.2.2-alpha.2` 升级指南的平台能力；约束为不引入新第三方依赖、不新增 Maven 模块、不新增数据库表（调度在 standalone 模式仍为内存实现）。
- **LLM 能力**：`dsh-java-domain` 新增 LLM 重试策略与错误分类等能力。
- **可观测性**：OTLP 导出器按 `dsh.otel.enabled=true` 条件装配，端点 `dsh.otel.exporter.otlp-endpoint` 默认 `http://127.0.0.1:4318/v1/traces`；修复无默认构造器导致 Spring 上下文启动失败。

### 变更 / 优化

- 补齐此前遗漏项：迁移 SQL 文件名规范、护栏三件套（Guardrails）、内容寻址存储（CAS）、`Workspace` 实体、SHA-256 实现。
- SQL 脚本 `lead` 关键字统一调整为 `leader`。
- 预置插件规范化：`dsh-demo-plugin`（DSH_NODE_BRIDGE，入口 `index.js`）与 `sample-tools-plugin`（JAVA_NATIVE，jar `sample-tools-plugin-1.0.0.jar`）随 `harness.yml` 预置，打包时拷入 `dist/plugins/`。
- 补充适配器与检索能力及其单元测试：HTTP MCP 资源端口、目录选择器后端、SenseVoice 语音、本地子进程执行、Bing / Google 翻译、Cpython PTC、Lucene 会话检索索引、飞书消息/配对/WS 网关、OTLP 导出器等。

### 修复

- 数字人 / 协同表缺失建表语句（`table doesn't exist`）。
- OTLP 导出器无默认构造器导致 Spring 上下文启动失败。
- 数据迁移补齐：`token_snapshot`、`anonymous_user_id`、`checkpoint`、`message_feedback`、`slash_command`、`spill_ref`、`workspace`、`agent_team` 等迁移脚本。

### 工程 / 打包

- 新增 `scripts/check-sql-parity.sh`：校验 `schema.sql` / `dsh_java.sql` / `db/migration` 三处表集合口径一致（并校验 README 声明表数量）。
- 重新打包：从 `../dsh-java`、`../dsh-java-plugins` 收集 0.2.2 exec 构件重建 `dist/` 运行目录。
- `dist/dsh-java-app.jar` 与根目录缓存 `dsh-java-app.jar` 同步刷新至 dsh-java 0.2.2 exec 构件（哈希一致校验）。

## 版本号：0.2.1

- 更新日期：2026-10-12

### 新增

- `package.sh` 一键打包脚本：从 `../dsh-java`、`../dsh-java-plugins` 收集构件并组装 `dist/` 运行目录（支持 `--build` 先构建再打包）。
- `dist/start.sh` 启动脚本：JDK 17+ 校验、参数透传 Spring Boot；新增 `--app=<name>` 可直接启动 `apps/` 下的插件应用（mysql / mall / oceanbase / dameng）。
- `start-local-jar.sh`（standalone + 内置 H2）、`start-mysql-jar.sh`（MySQL 数据源）两个快捷启动脚本。
- `dist/workspaces/` 空目录（Harness `workspace.root: ./workspaces`），打包时自动创建，启动前自动补齐。
- `dist/plugins/`（Harness `plugins.install-root: ./plugins`），打包时拷贝四个 plugin jar。

### 变更

- 产物瘦身：主程序与四个插件 app 改用 exec 打包，默认 jar 为瘦 jar（可上传 Maven Central），fat jar 输出为 `*-exec.jar` 且不随仓库分发。
- 目录重构：原 `resources/` 拆分为 `apps/`（仅 app，可独立运行）与 `plugins/`（仅 plugin jar），旧目录在打包时自动清理。
- 四个插件 app 端口收敛：mysql 8091、mall 8092、oceanbase 8093、dameng 8094。

## 版本号：0.2.0

- 更新日期：2026-10-11
- 初始化发布工程结构。

## 版本号：0.1.0

- 更新日期：2026-10-08
- 初始化版本。
