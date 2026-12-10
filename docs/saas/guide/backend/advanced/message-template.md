# 消息模板对接（无需二开 `core/*`）

自 v5.2.1 起，SaaS 版内置统一的消息模板内核 `core/communication/template/`。业务代码和插件通过**事件、Provider、数据库种子或内联 options** 接入即可，不需要修改 `core/*` 下的任何消息板块。多租户场景的额外约定见文末「SaaS 多租户差异」。

## 1. 内核一览

| 角色 | 类 / 位置 | 作用 |
|---|---|---|
| 门面 | `core\communication\template\MessageTemplateFacade` | 统一入口：`render()`、`registeredTemplates()`、`clearCache()` |
| 解析器 | `core\communication\template\MessageTemplateResolver` | 按 code + source 选模板，管理 Provider 与缓存；SaaS 版自动注入 `tenant_id` |
| 模板 DTO | `core\communication\template\MessageTemplate` | 模板字段归一化（`fromArray()`） |
| 契约 | `contract\TemplateProviderInterface` / `contract\TemplateAdapterInterface` | 自定义来源与渠道适配器 |
| 内置 Provider | `provider\{Inline,Event,Database,Operator}TemplateProvider`、`CustomProviderRegistry` | 按固定顺序解析 |
| 适配器 | `adapter\{Email,Sms,Notify,Webhook}TemplateAdapter` | 输出各渠道所需的渲染结构 |
| 注册事件 | `event\MessageTemplateRegisterEvent` | 事件名 `communication.template.register` |
| 种子同步 | `core\business\message\MessageDataSync` | 导入 `resource/data/message/category.php`，SaaS 版构造器接收 `(source, tenantId, connection)` |

渠道字符串为 `system`（站内信）、`email`、`sms`、`webhook`，**不是** `notify`。

## 2. 四种对接方式（均不改 `core/*`）

### 方式 A：后台模板（最快）

后台「消息模板」创建的模板固定写入 `source=user`，由 `DatabaseTemplateProvider` 解析。SaaS 版通过 `TenantScope` 自动按租户过滤。适合运营可自行维护的内容。保存后服务会自动调用 `MessageTemplateFacade::clearCache()`。

### 方式 B：租户数据种子（推荐落库）

在插件资源包的 `resource/data/message/category.php` 中声明分类、定义与模板，`source` 写 `plugin:{name}`：

```php
return [
    'category' => ['key' => 'demo', 'title' => 'Demo 通知'],
    'definitions' => [[
        'key' => 'demo.welcome',
        'title' => '欢迎通知',
        'templates' => [[
            'type' => 'email',              // 等价于 channel
            'key' => 'demo.plugin_welcome', // 等价于 code
            'title' => 'Demo 欢迎邮件',
            'subject' => '{site_name} 欢迎您，{nickname}',
            'content' => '<p>您好，{nickname}：{sent_at}</p>',
        ]],
    ]],
];
```

- SaaS 版由 `TenantMessageSyncService::sync($pluginKey, $tenantId, $mode)` 调用 `MessageDataSync('plugin:'.$key, $tenantId, $connection)` 导入；平台安装只「上架」，租户安装/卸载才导入/清理。
- 卸载时按 `source=plugin:{name}` 清理分类/定义/模板关联，用户自建数据（`source=user`）不受影响。
- 模板 `key` 约束：`required|max:100|regex:/^[a-z0-9_.-]+$/`。

### 方式 C：事件注册静态模板（不落库）

在插件自己的 `config/event.php` 绑定事件，监听器继承 `BaseListener` 并通过 `addTemplate()` / `addProvider()` 注册。**无需改主应用 `backend/config/event.php`，也无需改 core。**

```php
// plugin/{name}/config/event.php（use 实际命名空间）
return [
    'communication.template.register' => [
        [\plugin\demo\app\listener\DemoTemplateRegisterListener::class, 'handle'],
    ],
];
```

```php
use core\communication\template\event\MessageTemplateRegisterEvent;
use core\foundation\base\BaseListener;

final class DemoTemplateRegisterListener extends BaseListener
{
    protected function process($event): void
    {
        if (!$event instanceof MessageTemplateRegisterEvent) {
            return;
        }
        $event->addTemplate([
            'channel'  => 'email',
            'code'     => 'demo.plugin_welcome',
            'source'   => 'plugin:demo',
            'origin'   => 'event',
            'managed'  => false,
            'priority' => 90,
            'title'    => 'Demo 欢迎邮件',
            'subject'  => '{site_name} 插件模板测试 · {nickname}',
            'content'  => '<p>您好，{nickname}：{sent_at}</p>',
            'enabled'  => true,
        ]);
    }
}
```

- 事件在首次 `resolve()` / `registeredTemplates()` / `registerTemplate()` 时懒触发一次。
- 事件模板按 `channel|source|code` 去重；同一来源内按 `priority` 数值小者优先。
- `addProvider()` 可传类名或实例，同一 `source()` 重复注册会抛异常。
- SaaS 注意：事件静态模板 DTO 不携带 `tenant_id`，是进程级共享的；多租户差异化请走方式 B 或方式 D。

### 方式 D：自定义 Provider（动态 / 外部模板）

当模板来自外部服务、运营商网关或需要按租户动态计算时，实现 `TemplateProviderInterface` 并在事件中注册：

```php
use core\communication\template\contract\TemplateProviderInterface;
use core\communication\template\MessageTemplate;

final class VipTemplateProvider implements TemplateProviderInterface
{
    public function source(): string { return 'plugin:vip'; }

    public function supports(string $channel, array $context): bool
    {
        return ($context['source'] ?? null) === 'plugin:vip';
    }

    public function find(string $channel, string $code, array $context): ?MessageTemplate
    {
        // SaaS 多租户：按 context['tenant_id'] 自行过滤
        return MessageTemplate::fromArray([
            'channel'  => $channel,
            'code'     => $code,
            'source'   => 'plugin:vip',
            'origin'   => 'custom',
            'priority' => 100,
            'content'  => 'VIP 通知：{name}',
        ]);
    }

    public function describe(): array { return ['source' => $this->source()]; }
    public function cacheable(): bool { return true; }
    public function priority(): int { return 100; }
}
```

```php
// 在通信模板注册事件中：
$event->addProvider(VipTemplateProvider::class);

// 或运行时：
MessageTemplateFacade::resolver()->registerCustomProvider(new VipTemplateProvider());
```

`source()` 不得使用保留字 `inline`、`database`、`event`、`operator`、`custom`、`user`、`system`。

### 附：内联模板（一次性，不注册）

```php
$rendered = MessageTemplateFacade::render('system', null,
    ['name' => '张三'],
    ['source' => 'inline', 'subject' => 'Hi {name}', 'template' => '<p>{name}</p>']
);
```

## 3. 发送时按 code 选择并渲染

统一入口：

```php
MessageTemplateFacade::render(
    string $channel,
    ?string $code,
    array $vars,
    array $options = []
): ?array
```

| 渠道 | 返回结构 |
|---|---|
| `email` | `['subject' => ..., 'content' => ...]` |
| `sms` | `['template_id' => ..., 'data' => [...], 'gateway' => ...]` |
| `system` | `['title' => ..., 'content' => ..., 'button_template' => ..., 'url' => ..., 'uni_url' => ...]` |
| `webhook` | `['url' => ..., 'payload' => ...]`（只渲染，不执行 HTTP 请求） |

示例：

```php
use core\communication\template\MessageTemplateFacade;

// 邮件：显式 source + code
$mail = MessageTemplateFacade::render('email', 'demo.plugin_welcome',
    ['nickname' => '张三', 'site_name' => 'Demo'],
    ['source' => 'plugin:demo']
);

// 短信：按场景解析
$sms = MessageTemplateFacade::render('sms', null,
    ['code' => '123456'],
    ['source' => 'system', 'scene' => 'login', 'gateway' => 'aliyun']
);

// 更高层封装：
// MailService::sendWithTemplate($to, $code, $vars, $options)
// AliSmsService / TencentSmsService::sendWithTemplate($to, $vars, $options)
// MessagePusher::sendWithTemplate($userIds, $definitionKey, $vars, ...)
```

**选择规则**（解析顺序）：

1. code 候选：`inline` → 显式 `$code` → `options['template']` → `options['definition_key']` → `{channel}.{scene}` → `{scene}` → `config(defaults.{channel})`。
2. source 候选：显式 `options['source']` 优先，否则 `config(priority.{channel})`，默认 `['inline', 'user', 'plugin:*', 'system', 'operator']`。
3. Provider 顺序固定：`Inline → Event → Database → CustomProviderRegistry → Operator`。
4. `options` 只认白名单：`template`、`source`、`subject`、`title`、`gateway`、`definition_key`、`scene`、`tenant_id`、`url`、`payload_template`；其他字段被忽略。
5. 显式指定 code 或 source 却未命中时抛 `TemplateNotFoundException`；未显式指定时返回 `null`。
6. SaaS 版：`TenantContext` 非 single 模式时，`tenant_id` 会自动注入上下文并参与缓存键。

## 4. 后台枚举与预览

| 能力 | 接口 | 权限码 |
|---|---|---|
| 已注册模板 | `GET /content/message/template/registered` | `message:template:list` |
| 预览渲染 | `POST /content/message/template/preview` | `message:template:read` |

`registeredTemplates()` 汇总事件、数据库与自定义 Provider 的模板，过滤 `source=user`，返回 `source/type/key/title/origin/managed/value/label`；`inline` 不在枚举范围内。预览请求体支持 `type`、`mode`（`database` / `inline` / `custom`）、`key`、`source`、`vars`、`inline_template` 等字段。

## 5. SaaS 多租户差异

| 项 | 标准版 | SaaS 版 |
|---|---|---|
| `tenant_id` 上下文 | 不注入 | `MessageTemplateResolver::normalizeContext()` 在 `TenantContext::isSingleMode()` 为 false 且调用方未传时自动注入 |
| 数据库模板查询 | `Template::withoutGlobalScopes()` | `Template::query()`，`TenantScope` 生效 |
| 唯一键 | `(source, type, key)` | `(tenant_id, source, type, key)`，索引 `uk_tenant_source_type_key` |
| 同步入口 | `php webman madong:migrate-message {plugin}` | `TenantMessageSyncService::sync($pluginKey, $tenantId, $mode)` |
| 事件静态模板 | 进程级共享 | 同样不携带 `tenant_id`，需由自定义 Provider 自行隔离或改用 DB 种子 |
| `McpTenant` | 不存在 | MCP 工具租户上下文助手，**消息模板内核不调用它** |

`tenant_id = 0` 表示平台/单租户数据。迁移 `2026_12_04_000001_message_template_source_fields.php` 负责字段与唯一键调整。

## 6. 关键约束与排错

- `source` 语义：`inline`（调用处内容）、`user`（后台自建）、`system`（框架内置）、`plugin:{name}`（插件内置/种子）、`operator`（运营商），以及自定义 Provider 的非保留来源。
- `payload_template` 是 Webhook 结构化字段模板，存 JSON 字符串；支持点路径与 `\.` 转义，值中的 `{var}` 会被渲染；为空时退化为普通变量集合。
- 邮件 HTML 变量默认转义，`raw_` 前缀放行；站内信正文经 `HtmlSanitizer` 白名单清洗。
- 数据库模板变更后必须 `MessageTemplateFacade::clearCache()`（后台保存已封装）。
- 模板未生效时依次检查：渠道字符串是否为 `system`、source 是否被显式限定、code 是否符合正则、`enabled` 是否为真、Provider 的 `supports()` 是否放行、租户上下文是否正确、是否有更高优先级模板命中。

## 7. 参考实现

- `core/communication/template/MessageTemplateFacade.php`、`MessageTemplateResolver.php`
- `config/event.php` 中 `communication.template.register` 绑定
- `tests/integration/MessageTemplateTenantIsolationTest.php`（`TenantAwareTestProvider` 演示租户处理）
- `app/service/admin/content/message/TemplateService.php`、`app/adminapi/controller/content/message/TemplateController.php`
- `app/queue/redis/SendEmailCode.php`、`app/service/api/system/CaptchaService.php`（真实发送调用点）
