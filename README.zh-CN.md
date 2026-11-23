# JustOneAPI MCP Server

简体中文 | [English](README.md)

在 ChatGPT、Codex、Cursor、Hermes Agent 等 MCP 客户端中使用 JustOneAPI。

JustOneAPI MCP 可以帮助你的 AI 助手查找合适的 JustOneAPI 接口、查看接口需要的参数，并在完成
JustOneAPI 授权后调用接口。

## 支持的客户端

JustOneAPI MCP 支持远程 Streamable HTTP 和本地 stdio。当前已验证及兼容方式包括：

- ChatGPT Web 自定义 MCP 连接：需在高级 OAuth 设置中明确选择 DCR；已有 DCR 连接已验证可读取目录。
- Codex CLI 和 Codex IDE 扩展：显式指定 DCR 的 OAuth 路径，已验证。
- Claude 网页版已验证可使用 JustOneAPI 预注册的 Client ID 完成 OAuth。
- Cursor、Hermes Agent 及其他支持自定义请求头的客户端：现有 API Token 兼容方式。
- Claude Desktop 和 Claude Code 的 OAuth 尚未验证。Claude Code 可继续使用现有 API Token 请求头。

截至 2026-10-22，ChatGPT 的 CIMD 接入存在授权失败问题，暂不推荐。仅填写地址并选择 OAuth
可能自动使用 CIMD；DCR 成功不代表 CIMD 可用。CIMD 将在服务端网络访问和完整授权流程验证
通过后恢复推荐，不以服务器迁移完成作为可用保证。现有正常工作的 DCR 连接可以继续使用。

能否连接取决于客户端支持的 OAuth 注册方式及账号或工作区策略。暂不支持 OAuth 的客户端仍可
继续使用原有 API Token 请求头或本地 stdio。

## 快速接入

### 使用 OAuth 的远程 HTTP

使用下面的地址，并按所用客户端的步骤配置 OAuth。

```text
https://mcp.justoneapi.com/mcp
```

兼容的客户端会发现受保护资源信息，跳转到 `auth.justoneapi.com`，并申请授权页展示的 MCP
权限。不需要把 JustOneAPI API Token 粘贴进客户端。具体入口、OAuth 注册方式和账号限制因
客户端而异。ChatGPT 的自动发现可能优先选中 CIMD，请核对实际注册方式。

#### 各客户端接入方式

- **ChatGPT Web：**如账号要求，先在设置中启用 `Developer mode`。进入 `Plugins`，点击
  `+ → Add custom MCP server`，填写名称、说明和上面的 `/mcp` 地址。Authentication 选择
  `OAuth`，展开 `Advanced OAuth settings`，等待发现完成，然后将 `Registration method`
  改为 `Dynamic Client Registration (DCR)`。确认 `Registration URL` 为
  `https://auth.justoneapi.com/oauth2/register`，按需要选择 scope，再创建并安装插件。无需填写
  client ID、client secret 或静态 API Token。随后在连接或调用受保护工具时登录 JustOneAPI
  并批准授权。如果没有 DCR 选项，使用下方 Codex DCR 方式或联系支持，不要反复重试默认 CIMD。
- **Codex CLI / IDE 扩展：**执行下面的命令。当前推荐显式使用已经验证的 DCR 注册路径：

```bash
codex mcp add justoneapi \
  --url https://mcp.justoneapi.com/mcp

codex mcp login justoneapi \
  --oauth-client-registration dcr
```

Codex CLI 和 Codex IDE 扩展共享 MCP 配置；ChatGPT Web 连接需要单独设置，不会继承 Codex
登录时选择的 DCR。参见 [OpenAI MCP 官方文档](https://developers.openai.com/codex/mcp/)和
[OpenAI 认证说明](https://developers.openai.com/plugins/build/auth)。

若授权请求中的 `client_id` 是 `https://chatgpt.com/oauth/client.json`，该请求使用 CIMD。
请核对高级设置中的注册方式；`invalid_request` 也可能有其他原因。DCR 仍失败时，向支持提供
发生时间、注册方式和错误信息，不要发送 API Token、授权码或其他凭据。

#### Claude 网页版

1. 在 Claude 打开 **Plugins**，选择 **Add → Add custom connector**。填写名称和
   `https://mcp.justoneapi.com/mcp`，点击 **Continue**。
2. 选择 **Sign in now** 和 **Use your own OAuth client**。打开
   [JustOneAPI MCP 接入指南](https://justoneapi.com/zh/mcp)，展开手动配置并选择 **Claude 网页版**。
   将公开 Client ID 复制到 **OAuth client ID**，将 **OAuth client secret** 留空，然后点击 **Add**。
3. 登录自己的 JustOneAPI 账号，核对申请的权限，选择 API Token 并批准连接。

可以让 Claude 调用 `get_account_balance` 免费验证授权。

授权页会展示申请的 scope。账户 Owner 可以选择已有 API Token 或创建专用 Token；Token
Member 只能使用分配给自己的固定 Token。后续断开应用只会撤销该 OAuth 连接，不会停用或
删除所绑定的 API Token。

### 使用现有 API Token 的远程 HTTP

Claude Code 可通过 `--header "Authorization: Bearer your_token"` 使用现有 API Token。
支持 JSON 配置的客户端可参考下面的请求头配置。

```json
{
  "mcpServers": {
    "justoneapi": {
      "url": "https://mcp.justoneapi.com/mcp",
      "headers": {
        "Authorization": "Bearer your_token"
      }
    }
  }
}
```

Catalog 构建和动态发布使用内置的公开安全校验，不需要运维侧额外配置安全词表或 Secret。
接口调用和账户工具完整返回上游响应，不会被 MCP 层截断。

### 本地 stdio

截至 2026-08-25，npm 的 `latest` 仍是旧版 `1.0.1`，不是仓库中的 2.0 实现。如果必须在本地
使用 stdio，请固定版本，避免把旧 CLI 当作与线上 v2 服务完全相同的实现：

```json
{
  "mcpServers": {
    "justoneapi": {
      "command": "npx",
      "args": ["-y", "justoneapi-mcp@1.0.1"],
      "env": {
        "JUSTONEAPI_TOKEN": "your_token"
      }
    }
  }
}
```

旧版 `1.0.1` 支持 Node.js 18 或更高版本，其工具结构不等同于线上 v2。OAuth 只用于远程
Worker；stdio 仍从本地读取 `JUSTONEAPI_TOKEN`。2.0 发布到 npm 后，再按实际 dist-tag 更新
这里的版本说明。

## 认证与权限范围

远程服务允许匿名执行 `initialize`、`tools/list`、`ping` 和初始化完成通知。
`list_platforms`、`search_endpoints`、`get_endpoint_schema` 三个目录工具也无需 Token 或登录，
只读取公开接口目录，不查询账户，也不调用收费 API。

使用 `2026-07-28` 协议的无状态客户端也可匿名调用 `server/discover`，代替旧版初始化握手。

只有 `call_endpoint`、`get_account_balance`、`get_usage_summary` 需要 API Token 或 OAuth 授权。
未提供凭据时返回 HTTP 401，客户端可通过 Bearer 认证指引发现授权服务器。公开工具声明为
`noauth`，受保护工具保留对应的 OAuth scope。

OAuth 用户在授权页选择要绑定的 API Token，不需要把 Token 粘贴进客户端。现有 API Token 远程
兼容方式使用：

```text
Authorization: Bearer your_token
```

本地 stdio 方式也可以使用：

```text
JUSTONEAPI_TOKEN=your_token
```

本地 stdio 使用上面的环境变量；不要把真实 Token 提交到仓库。

受保护的 OAuth 调用按最小权限使用以下 scope：

- `mcp:api:call`：调用 JustOneAPI 接口。
- `mcp:account:read`：查看余额和用量。

原有 `mcp:catalog:read` scope 继续兼容已有授权，但目录查询不再要求这个权限。
如果请求主动携带无效或过期的 OAuth 凭据，仍会拒绝，不会自动降级为匿名请求。

`call_endpoint` 可能按 OAuth 绑定的 API Token 当前价格、权限、余额及预算产生费用。它会先校验
接口和参数，再换取短时委托 Token，随后只向上游发起一次请求。对于超时、网络异常或 HTTP
502/503/504 这种结果不确定的情况，不会自动重试。

原有 API Token 仍按既有 query/form 方式传给 JustOneAPI 后端。OAuth Access Token 和委托
Token 不会写入后端 URL 或表单；委托 Token 只通过 Authorization Bearer 请求头发送。

## 运维发布方式

生产环境当前使用 `dual` 模式。OAuth 是独立新增并由开关控制的能力，这些开关继续作为发布和
回滚边界：

- `JUSTONEAPI_OAUTH_MODE=off`：远程服务保持原有模式，并隐藏 OAuth 发现信息。
- `JUSTONEAPI_OAUTH_MODE=dual`：只在准确的 `https://mcp.justoneapi.com` origin 上同时接受原有
  API Token 和标准 OAuth。
- 预览地址和 `workers.dev` 即使配置为 `dual`，也始终只按 legacy 模式运行。

Worker 使用 `private_key_jwt` 调用授权服务器的 introspection 和 RFC 8693 token exchange。
私有 JWK Set 与 active `kid` 必须保存在 Worker Secret 中，禁止提交 `.dev.vars`、PEM 或私钥
JWK。轮换时先同时发布新旧公钥，再切换 active `kid`，经过重叠期后再删除旧密钥。

npm 2.0 会先通过 OIDC trusted publishing 发布到 `next` dist-tag。该版本的 Node.js 20、22、
24 smoke 检查全部通过后，由操作人员使用 npm 2FA 独立执行
`npm dist-tag add justoneapi-mcp@2.0.0 latest`。此步骤不使用 `NPM_TOKEN` 自动化。完整清单见
[RELEASE.md](RELEASE.md)。

## 使用示例

你可以直接对 MCP 客户端说：

```text
帮我找小红书笔记评论接口，并告诉我需要哪些参数
```

更多示例：

```text
抖音有哪些接口可以获取视频详情？
```

```text
帮我调用小红书笔记评论接口，笔记 ID 是 xxxxx。
```

```text
列出微博搜索相关接口，并说明每个接口适合什么场景。
```

```text
继续获取下一页结果。
```

```text
帮我查一下 JustOneAPI 余额。
```

```text
帮我看一下最近的接口调用量和消费情况。
```

```text
接口返回 code 400，帮我看看可能是哪个参数错了。
```

```text
接口返回 code 601 或 602，分别是什么意思？
```

AI 助手会查找可用的 JustOneAPI 接口，说明必填参数，在你提供所需参数后调用对应接口，也可以帮助解释常见返回码。

## 许可证

MIT
