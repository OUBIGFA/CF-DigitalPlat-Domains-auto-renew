# DigitalPlat 域名自动续期 Cloudflare 全新部署方案

生成时间：2026-06-03

## 1. 部署目标

部署一个全新的 Cloudflare Workers 定时任务，用于自动检查并续期 DigitalPlat 免费域名。

本方案的目标是：

1. Cloudflare Workers 负责执行续期逻辑。
2. Cloudflare Cron Triggers 负责每周定时触发。
3. Cloudflare KV 负责保存最近一次检查和续期状态。
4. Cloudflare Secrets 负责保存 DigitalPlat API Token。
5. 域名列表、续期窗口、续期类型等参数通过 Cloudflare Variables 配置。
6. 第一版只完成稳定自动续期，不加入复杂通知、数据库或额外管理后台。

## 2. 最终运行结构

```text
Cloudflare Cron Triggers
        ↓
Cloudflare Workers
        ↓
DigitalPlat API
        ↓
Cloudflare KV
```

说明：

| 组件 | 作用 |
| --- | --- |
| Cron Triggers | 按设定时间自动运行 Worker |
| Workers | 检查域名、判断是否续期、调用续期接口 |
| DigitalPlat API | 查询域名和执行续期 |
| Workers KV | 保存每个域名最近一次运行状态 |
| Secrets | 保存 DigitalPlat API Token |
| Variables | 保存域名列表和续期参数 |

## 3. 推荐资源命名

| 资源 | 推荐名称 |
| --- | --- |
| Worker | `digitalplat-auto-renew` |
| KV 命名空间 | `digitalplat-auto-renew-state` |
| KV 绑定名 | `DIGITALPLAT_STATE` |
| KV 状态 key | `domains-state` |

## 4. 推荐项目结构

```text
CF-DigitalPlat-Domains-auto-renew/
├─ src/
│  └─ index.ts
├─ package.json
├─ wrangler.toml
├─ README.md
└─ CLOUDFLARE_DEPLOYMENT_PLAN.md
```

文件用途：

| 文件 | 用途 |
| --- | --- |
| `src/index.ts` | Worker 主程序 |
| `package.json` | 本地开发、检查、部署命令 |
| `wrangler.toml` | Cloudflare 部署配置 |
| `README.md` | 日常部署和使用说明 |
| `CLOUDFLARE_DEPLOYMENT_PLAN.md` | 本方案文档 |

## 5. 定时运行配置

建议第一版每周运行一次：

```text
17 4 * * 1
```

含义：每周一 UTC 04:17 运行。

对应北京时间：每周一 12:17。

如果希望在北京时间凌晨运行，可改为：

```text
17 20 * * 0
```

含义：每周一北京时间 04:17 运行。

建议先使用每周一次。续期窗口默认是到期前 120 天，每周检查一次已经足够。

## 6. 配置项

### 6.1 必填 Secret

| 名称 | 说明 |
| --- | --- |
| `DIGITALPLAT_API_TOKEN` | DigitalPlat API Token |

这个值必须放在 Cloudflare Secret 中，不要写入仓库文件。

### 6.2 必填 Variable

| 名称 | 说明 |
| --- | --- |
| `DIGITALPLAT_DOMAINS` | 要自动检查和续期的域名列表 |

支持一行一个域名：

```text
example.dpdns.org
example.qzz.io
```

也支持逗号分隔：

```text
example.dpdns.org,example.qzz.io
```

程序应统一转成小写，并检查是否有重复域名。

### 6.3 可选 Variables

| 名称 | 默认值 | 说明 |
| --- | --- | --- |
| `DIGITALPLAT_API_BASE` | `https://domain-api.digitalplat.org/api/v1` | DigitalPlat API 地址 |
| `DIGITALPLAT_RENEW_BEFORE_DAYS` | `120` | 到期前多少天开始续期 |
| `DIGITALPLAT_RENEWAL_TYPE` | `free` | 续期类型 |
| `DIGITALPLAT_RENEWAL_YEARS` | `1` | 续期年限 |

## 7. `wrangler.toml` 建议内容

```toml
name = "digitalplat-auto-renew"
main = "src/index.ts"
compatibility_date = "2026-06-03"

[triggers]
crons = ["17 4 * * 1"]

[vars]
DIGITALPLAT_API_BASE = "https://domain-api.digitalplat.org/api/v1"
DIGITALPLAT_RENEW_BEFORE_DAYS = "120"
DIGITALPLAT_RENEWAL_TYPE = "free"
DIGITALPLAT_RENEWAL_YEARS = "1"

[[kv_namespaces]]
binding = "DIGITALPLAT_STATE"
id = "这里填写生产 KV namespace id"
preview_id = "这里填写预览 KV namespace id"
```

说明：

1. `DIGITALPLAT_API_TOKEN` 不写在 `wrangler.toml`，用 Secret 配置。
2. `DIGITALPLAT_DOMAINS` 可以写在 Cloudflare 控制台 Variables 中。
3. KV 的 `id` 和 `preview_id` 需要创建 KV 后再填入。

## 8. Worker 运行流程

Worker 每次运行时按以下流程执行：

1. 读取 `DIGITALPLAT_API_TOKEN`。
2. 读取 `DIGITALPLAT_DOMAINS`。
3. 读取续期参数，没有配置时使用默认值。
4. 校验域名列表是否为空。
5. 校验域名列表是否有重复项。
6. 调用 DigitalPlat API 获取域名列表。
7. 对每个配置域名单独检查。
8. 解析域名到期时间。
9. 计算距离到期还剩多少天。
10. 如果还没进入续期窗口，记录为 `skipped`。
11. 如果进入续期窗口，调用续期接口。
12. 续期成功记录为 `renewed`。
13. 续期失败记录为 `renew_failed`，并保存错误原因。
14. 所有结果写入 Cloudflare KV。
15. 如果本次有错误，让任务返回失败，便于在日志中发现问题。

## 9. DigitalPlat API 调用

默认 API 地址：

```text
https://domain-api.digitalplat.org/api/v1
```

需要调用的接口：

| 接口 | 用途 |
| --- | --- |
| `GET /domains` | 获取账号下域名列表 |
| `GET /domains/{domain}` | 查询单个域名详情 |
| `POST /domains/{domain}/renew` | 执行续期 |

续期请求体建议保持：

```json
{
  "renewal_type": "free",
  "years": 1
}
```

请求头需要包含：

```text
Authorization: Bearer DIGITALPLAT_API_TOKEN
Accept: application/json
Content-Type: application/json
User-Agent: digitalplat-auto-renew/1.0
```

## 10. 兼容处理要求

为了让部署更稳，Worker 代码应兼容 DigitalPlat API 可能出现的不同返回格式。

### 10.1 响应外层格式

应支持：

```json
{ "data": {} }
```

也支持直接返回对象：

```json
{ "domain": "example.dpdns.org" }
```

如果返回：

```json
{ "success": false, "error": "错误信息" }
```

应视为接口失败，并记录错误。

### 10.2 域名列表格式

应支持：

```json
{ "data": { "domains": [] } }
```

也支持：

```json
{ "domains": [] }
```

还应能处理单个 `domain` 对象。

### 10.3 域名名称字段

按顺序识别：

```text
domain, name, full_domain
```

### 10.4 到期时间字段

按顺序识别：

```text
expiry_date, expires_at, expiryDate, expiresAt, expiration_date
```

### 10.5 是否可续期字段

按顺序识别：

```text
can_free_renew, can_renew, renewable
```

如果该字段明确为 `false`，不执行续期。

如果该字段不存在，只根据剩余天数判断。

### 10.6 日期格式

应支持：

1. `YYYYMMDD`
2. `YYYY-MM-DD`
3. ISO 时间字符串
4. 以 `Z` 结尾的 UTC 时间字符串

## 11. KV 状态结构

KV key：

```text
domains-state
```

KV value 建议结构：

```json
{
  "updated_at": "2026-06-03T00:00:00Z",
  "domains": {
    "example.dpdns.org": {
      "expiry_date": "2026-12-31",
      "days_remaining": 211,
      "renew_before_days": 120,
      "status": "active",
      "last_action": "skipped",
      "checked_at": "2026-06-03T00:00:00Z",
      "last_error": null
    }
  },
  "last_run": {
    "started_at": "2026-06-03T00:00:00Z",
    "finished_at": "2026-06-03T00:00:05Z",
    "renewed_count": 0,
    "error_count": 0
  }
}
```

`last_action` 建议值：

| 值 | 含义 |
| --- | --- |
| `skipped` | 未进入续期窗口，没有续期 |
| `renewed` | 已成功续期 |
| `renew_failed` | 续期失败 |
| `check_failed` | 检查失败 |
| `not_found` | 配置的域名没有在账号中找到 |

如果某个域名从 `DIGITALPLAT_DOMAINS` 中移除，下一次运行时应从 KV 状态中清理。

## 12. 手动测试入口

建议 Worker 支持两个手动入口。

### 12.1 手动检查

```text
GET /run?dry_run=1
```

用途：检查配置和 API，不实际续期。

### 12.2 查看状态

```text
GET /state
```

用途：查看 KV 中保存的最近状态。

### 12.3 访问保护

如果开放 HTTP 入口，应增加 `ADMIN_TOKEN` Secret。

访问时使用：

```text
Authorization: Bearer ADMIN_TOKEN
```

没有正确 Token 时返回拒绝访问。

如果不想开放手动入口，也可以只保留 Cron Trigger。

## 13. 部署步骤

### 13.1 准备环境

1. 准备 Cloudflare 账号。
2. 开通 Workers。
3. 本机安装 Node.js。
4. 安装并登录 Wrangler。

### 13.2 创建项目文件

在仓库中创建：

1. `package.json`
2. `wrangler.toml`
3. `src/index.ts`
4. `README.md`

### 13.3 创建 KV

创建两个 KV 命名空间：

```text
digitalplat-auto-renew-state
digitalplat-auto-renew-state-preview
```

把生成的 id 填入 `wrangler.toml`。

### 13.4 配置 Secret

配置：

```text
DIGITALPLAT_API_TOKEN
```

如果启用手动入口，再配置：

```text
ADMIN_TOKEN
```

### 13.5 配置 Variables

配置：

```text
DIGITALPLAT_DOMAINS
```

按需配置：

```text
DIGITALPLAT_API_BASE
DIGITALPLAT_RENEW_BEFORE_DAYS
DIGITALPLAT_RENEWAL_TYPE
DIGITALPLAT_RENEWAL_YEARS
```

### 13.6 部署 Worker

部署完成后，在 Cloudflare 控制台确认：

1. Worker 已创建。
2. Cron Trigger 已出现。
3. KV 已绑定。
4. Secret 已保存。
5. Variables 已保存。

## 14. 验证步骤

### 14.1 配置验证

确认以下配置存在：

1. `DIGITALPLAT_API_TOKEN`
2. `DIGITALPLAT_DOMAINS`
3. `DIGITALPLAT_STATE` KV 绑定
4. Cron Trigger

### 14.2 Dry-run 验证

执行一次 dry-run，确认：

1. Worker 可以启动。
2. 可以读取域名列表。
3. 可以访问 DigitalPlat API。
4. 可以解析域名到期时间。
5. 可以计算剩余天数。
6. 不会真正调用续期接口。

### 14.3 状态验证

检查 KV 中是否出现：

```text
domains-state
```

确认里面包含：

1. `updated_at`
2. `domains`
3. 每个域名的 `checked_at`
4. 每个域名的 `last_action`
5. `last_run`

### 14.4 正式运行验证

正式运行一次后：

如果未进入续期窗口，应看到：

```text
last_action = skipped
```

如果进入续期窗口并成功，应看到：

```text
last_action = renewed
```

如果失败，应看到：

```text
last_action = renew_failed
last_error = 明确错误原因
```

### 14.5 定时验证

等到下一个 Cron 时间后确认：

1. Cloudflare 日志有运行记录。
2. KV 中 `updated_at` 已更新。
3. 域名的 `checked_at` 已更新。

## 15. 日常维护

日常只需要关注三件事：

1. DigitalPlat API Token 是否有效。
2. `DIGITALPLAT_DOMAINS` 是否包含所有需要管理的域名。
3. KV 中最近一次状态是否正常更新。

当新增域名时，只需要更新 `DIGITALPLAT_DOMAINS`。

当 DigitalPlat API Token 变更时，只需要更新 `DIGITALPLAT_API_TOKEN` Secret。

当想调整续期窗口时，修改 `DIGITALPLAT_RENEW_BEFORE_DAYS`。

## 16. 第一版不做的内容

第一版不建议加入：

1. 复杂通知系统。
2. 数据库。
3. 管理后台。
4. 多账号管理。
5. 把 Token 写入代码或配置文件。
6. 把运行状态写回 Git 仓库。

这些可以作为后续增强，不影响第一版自动续期闭环。

## 17. 完成标准

满足以下条件后，可以认为全新 Cloudflare 部署完成：

1. Worker 已部署。
2. Cron Trigger 已配置。
3. KV 已绑定。
4. `DIGITALPLAT_API_TOKEN` 已配置为 Secret。
5. `DIGITALPLAT_DOMAINS` 已配置为 Variable。
6. 手动 dry-run 成功。
7. KV 中生成 `domains-state`。
8. Worker 能正确记录 `skipped`、`renewed` 或失败原因。
9. 定时任务能在设定时间自动运行。

