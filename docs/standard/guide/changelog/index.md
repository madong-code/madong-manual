# 更新日志

> 本文档按版本记录主要变更。升级前请先阅读[升级指南](./upgrade.md)、[部署](../deploy/index.md) 与[二开 - 升级与兼容](../dev-guide/upgrade.md)。

## 版本记录

> 单文件模式：下方为版本索引，点击可跳转至同页「[各版本详情](#各版本详情)」；当前标准版的完整能力见 [v5.x（当前标准版）](#v5x)。v5.1 系列另有独立文件：[v5.1 更新日志](./v5.1.md)、[v5.1.1 更新日志](./v5.1.1.md)、[v5.1.2 更新日志](./v5.1.2.md)、[v5.1.3 更新日志](./v5.1.3.md)、[v5.1.4 更新日志](./v5.1.4.md)、[v5.1.5 更新日志](./v5.1.5.md)、[v5.1.6 更新日志](./v5.1.6.md)。

- [v5.1](./v5.1.md) — v5.1 系列：架构与核心能力总览（独立文件）
- [v5.1.6](./v5.1.6.md) — 2026-12-09：通知接口对象级授权修复（issue #2）、统一消息模板内核、第三方登录配置中心与 8 平台支持、系统配置测试与安装插件稳定性（独立文件）
- [v5.1.5](./v5.1.5.md) — 2026-11-05：JWT 密钥安全加固与后台身份复核、导出路径遍历修复、安装流程与 CLI 交互优化、安装向导构建默认关闭、回归用例与文档补齐（独立文件）
- [v5.1.4](./v5.1.4.md) — 2026-10-28：前台站点配置体系、会员中心重构、全站搜索、会员接口异常分级与半登录态兜底、会员菜单可见性修正、迁移路径切换为源代码开放、后台通用 CRUD 刷新条件保留与弹窗滚动条修复（独立文件）
- [v5.1.3](./v5.1.3.md) — 2026-10-10：插件前置依赖校验（support_app 多依赖）、插件开发期前端同步支持额外端点（h5/uniapp）、cms 依赖声明（独立文件）
- [v5.1.2](./v5.1.2.md) — 2026-09-17（标签覆盖至 2026-10-09）：消息模板来源隔离与同步命令、插件资源目录归位 data/*、权限码三方对齐、工作流引擎 composer 依赖化、云存储私有读与附件管理增强（独立文件）
- [v5.1.1](./v5.1.1.md) — 2026-09-11：MCP 协议支持、插件路径统一、消息通知增强、依赖与配置更新（独立文件）
- [v5.1.0](#v510) — 2026-07-22：多租户 SaaS 模板体系、安装器与租户隔离增强、Web 前端全量重构
- [v5.0.1](#v501) — 2026-07-01：键值编辑与富文本组件、依赖更新
- [v5.0.0](#v500) — 2026-06-25：文档体系、Web 终端、插件市场、代码生成器
- [v5.0](#v50) — 初始版本：webman 2.x + ThinkORM + mono 前端 + 插件系统 + 代码生成器

## v5.x（当前标准版） {#v5x}

### 架构

- 后端：PHP 8.2+ / Webman 2.2 / Laravel Illuminate Database 11（非 think-orm）。
- 后台前端：`template/admin`，Vben Admin 5.7 内核（inline `src/core/`），Vue 3 + Element Plus，pnpm monorepo，Node ^22.18 || ^24。
- 前台前端：`template/web`，Nuxt 4（当前 `ssr: false`，3 种路由模式 frontend/backend/hybrid）。
- 安装向导：`template/install`，轻量 SPA，6 步 + SSE 进度，生成 `install.lock`。

### 后端能力

- 严格四层架构：Controller → Service → Dao → Model（仅向下依赖）。
- OpenAPI 注解路由（`#[OA\...]`），自动生成 `/adminapi/openapi` 文档。
- JWT 鉴权 + `#[Permission(code)]` 注解 + Casbin RBAC 权限体系。
- 通用 `Crud` 控制器（列表/增删改/回收站/导入导出）。
- 内置高级能力：Web 终端（phpseclib + SSE）、应用插件（运行时 `backend/plugin/`）、查询构造器（`madong/query` 的前缀过滤）、消息推送（`MessagePusher` + webman/push WebSocket）、统一消息模板（`MessageTemplateFacade`，支持邮件/短信/站内信/Webhook，无需二开 `core/*` 即可对接）、内容审核（可插件扩展类型）。对接方式见[消息模板对接](../backend/advanced/message-template.md)。
- Phinx 迁移、Redis 3 连接组、MySQL 表前缀 `md_`。

### 前端能力

- admin：`useCrud` + `CrudSchema` 声明式 CRUD、`BaseService` 请求封装、`CellDictTag`/`ApiDict` 字典渲染、前缀约定、`$t` 国际化、角色/权限路由守卫。
- web：`request`（fetch 默认导出）、`routes.ts` meta、多租户 `X-Tenant-Id`、Token 刷新队列、SSE。

### 工具链

- `skills/` AI 技能库，覆盖后端/前端/主题，支持 CodeBuddy/Cursor/Trae/Copilot 同步。
- 脚手架命令：`madong-make:*`（单文件）、`madong-plugin:*`（插件）、`install:madong` 等。
- 部署模板：admin `nginx.conf` + `Dockerfile`、web `Dockerfile`、Supervisor 配置。

## 升级提示

- 从旧版升级需：读 changelog → 执行迁移 → `composer update` / `pnpm install` → 重新构建前端 → 重启服务。
- 框架核心（`backend/core/`、前端 `packages/scripts/internal`）保持只读，不随业务升级改写。

---

## 各版本详情

### v5.1.6 {#v516}

> 发布日期：2026-12-09 · 标准版 · `backend` tag `v5.1.6`（`c5d91de`）

- 安全修复：通知按 id 读取/标记/单条与批量删除统一按当前管理员 `receiver_id` 限定，`Message` 新增局部 `ownedBy()` Scope，非本人消息返回 404（GitHub Issue #2）
- 统一消息模板：新增 `core/communication/template` 解析与渲染内核，覆盖邮件/短信/站内信/Webhook；支持同 `code` 多来源、种子模板修改留痕与 Webhook 字段模板；表结构新增 `payload_template`/`is_modified`/`modified_by`/`seed_snapshot`，唯一键改为 `source + type + key`
- 认证与第三方登录：接入认证场景验证码模板与异步邮件发送、号码认证短信验证码；新增第三方登录配置中心（QQ/微信/微博/抖音/公众号/小程序/Gitee/GitHub 共 8 平台），重构认证状态机，支持邮箱/手机号注册绑定、OAuth 中继与回调配置保存；绑定手机号后清除会员缓存
- 系统配置：开放按分组读取配置，新增邮箱/短信测试发送入口与登录前站点信息接口 `/auth/site-info`
- 安装与插件：`DownloadCommand` 默认 Git 克隆、多镜像回退与 ZIP 下载并自动探测代理；插件卸载增加 92% SSE 进度，定时任务增加生命周期防护
- 安全与稳定性：远程图片拉取统一 SSRF Guard，修复站点首页跳转、部门树根节点、`AdminException` 签名、Windows 跨盘符移动、缓存隔离与 SSE 错误响应；邮件中继失败回退直连
- 回归：135 用例 / 353 断言通过；新增 11 个通知归属回归用例

*详见 [v5.1.6 更新日志](./v5.1.6.md)，对接方式见[消息模板对接](../backend/advanced/message-template.md)。*

### v5.1.5 {#v515}

> 发布日期：2026-11-05 · 标准版

- 安全加固：导出下载路径遍历（任意文件读 / 删）、JWT 硬编码回退密钥；后台鉴权改用已验证载荷并复核服务端 JTI 注册
- 安装流程：安装期生成随机 `JWT_SECRET`、新增 `php webman jwt:secret` 轮换命令、构建失败不阻断、CLI 非零退出码与密码按行读取、向导构建默认关闭
- 回归：新增安全与安装守门用例（60 用例 / 106 断言通过），`phpunit.xml` 与 `.gitignore` 同步
- 升级必读：存量部署先执行 `php webman jwt:secret` 再重启，旧令牌全部失效

*详见 [v5.1.5 更新日志](./v5.1.5.md)。*

### v5.1.4 {#v514}

> 发布日期：2026-10-28 · 标准版

- 前台站点配置体系、会员中心布局重构、全站搜索、页脚友情链接等功能批次（backend/web/admin 三端）
- 会员信息接口异常分级：401 仅限凭证失效，其余异常记日志返回 500，不再统一吞为 401
- 登录后用户信息拉取失败强制登出，消除「Token 有效但用户信息为空」的半登录态
- 会员菜单初始化数据统一登录可见（积分/余额/签到补齐 `is_no_auth`）；`.example.env` 补充 JWT 配置段
- 后台通用 CRUD 修复：工具栏刷新保留当前搜索条件（含未提交修改）并保持树形展开；弹窗滚动条恒贴最右缘、表单默认对半显示且新增 `formWidth` 配置
- 迁移路径切换完成：`backend/`、`template/web/`、`template/admin/` 三个稳定路径仓库已拉取最新代码并恢复为源代码开放方式（工作目录），迁移期源目录 `madong/source/*` 已删除

*详见 [v5.1.4 更新日志](./v5.1.4.md)。*

### v5.1.3 {#v513}

> 发布日期：2026-10-10 · 标准版

- 插件前置依赖校验：`support_app` 支持 string/array 双模式，任一前置插件未安装即阻断安装并聚合报错
- 插件开发期前端同步：`madong-plugin:transfer` 的 `resource` / `full` 支持 `template` 声明的额外端点（h5/uniapp），`extract` 补资源完整性告警
- cms 插件声明依赖 pay；安装检查失败消息聚合具体原因

*详见 [v5.1.3 更新日志](./v5.1.3.md)。*

### v5.1.1 {#v511}

> 发布日期：2026-09-11 · 标准版

- MCP 协议支持、插件路径统一、消息通知增强、依赖与配置更新

*详见 [v5.1.1 更新日志](./v5.1.1.md)。*

### v5.1.0 {#v510}

- 多租户 SaaS 模板体系、安装器与租户隔离增强
- Web 前端全量重构

### v5.0.1 {#v501}

- 键值编辑与富文本组件
- 依赖更新

### v5.0.0 {#v500}

- 文档体系、Web 终端、插件市场、代码生成器

### v5.0 {#v50}

- 初始版本：webman 2.x + ThinkORM + mono 前端 + 插件系统 + 代码生成器

---

*具体补丁版本与 breaking change 请以 `composer.json` / `package.json` 锁定版本及仓库 tag 为准；跨版本升级步骤见 [升级指南](./upgrade.md)。*
