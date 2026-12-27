# dsh-yellowurl-ami · 艾米AI找客户 DeepSeek Harness 连接器

> 本项目授权 [DSH Plugin](https://dsh-plugin.org/) 收录本仓库，并在该站展示插件信息。

> 国内分发：Gitee 源码仓库 `https://gitee.com/gitee0001/dsh-yellowurl-ami` + DSH「发现 · 自定义插件索引」（见下文「安装」）。

**一句话价值：** 装上它，在 DeepSeek Harness（DSH）对话里点一次「连接艾米AI找客户」完成 OAuth 授权，就能让 Agent 用 `mcp__ami__*` 工具查中国企业工商信息与公开联系方式、按地区 / 行业找客户、批量核验并导出带电话的 CSV 名单。

![连接流程：插件页点连接 → 浏览器授权 → 对话里自动调用 mcp__ami__* 工具](docs/preview.svg)

| 项目 | 内容 |
| --- | --- |
| 包名 | `dsh-yellowurl-ami` |
| 版本 | `1.0.1` |
| 能力分类 | 集成与连接（二级：办公与文档） |
| 支持的 profile | `web`、`desktop`（需要 `mcpManager` 与 `systemPrompt` 服务） |
| 兼容性 | DeepSeek Harness `>=0.3.0-rc.5 <0.4.0` |
| 认证方式 | OAuth 2.0：动态客户端注册 + PKCE S256（由 DSH 的 MCP 管理器完成） |
| 远程服务 | `https://api.yellowurl.cn/mcp`（Streamable HTTP）；授权服务 `https://agent.yellowurl.cn` |
| 许可证 | [MIT](LICENSE) |

## 安装

### 从 npm 安装（推荐）

在 DSH 所在机器上执行（Desktop 应用把 `web` 换成 `desktop`）：

```sh
dsh plugin --profile web add dsh-yellowurl-ami
dsh plugin --profile desktop add dsh-yellowurl-ami
```

### 从 Gitee 仓库安装

在 DSH 所在机器上执行（从 Gitee 仓库安装；Desktop 应用把 `web` 换成 `desktop`）：


```sh
dsh plugin --profile web add git+https://gitee.com/gitee0001/dsh-yellowurl-ami.git
dsh plugin --profile desktop add git+https://gitee.com/gitee0001/dsh-yellowurl-ami.git
```

或在 DSH 界面里从插件索引安装：

1. **插件 → 实验性插件** 打开 **自定义插件索引**（启用后 **已安装** 旁出现 **发现** 标签）。
2. **插件 → 发现 → 添加索引源**，填仓库根目录 `index.json` 的索引源：`git+https://gitee.com/gitee0001/dsh-yellowurl-ami.git`。
3. 在「发现」里搜索「艾米」→ 打开「艾米AI找客户」→ 点 **安装**（按仓库 commit 固定版本）。

装好后重启 DSH（或等热重载），在 **插件 → 已安装** 里能看到 **艾米AI找客户** 并处于开启状态。

> 也可以不装插件、直接把艾米当作自定义 MCP 服务器接入（AppKey 方式，见下文「备选：用 AppKey 接入」）。

## 连接账号（OAuth）

1. 打开 DSH 的 **插件** 页 → **艾米AI找客户** 详情页。
2. 在 **艾米AI找客户账号** 区块点 **连接艾米AI找客户**。
3. 浏览器会打开艾米AI找客户授权页（`https://agent.yellowurl.cn/oauth.php?action=authorize`），顶部显示 `DeepSeek Harness → 艾米AI找客户`。用艾米账号登录（未注册手机号自动注册），核对权限 **查询企业信息（`ami.read`）** 与 **导出名单（`ami.export`）**，点 **同意授权**。
4. 授权页跳回 `http://127.0.0.1:<DSH 端口>/mcp/oauth/callback/…`，显示「已收到授权，可以关闭此页」；回到 DSH，账号区块显示 **已连接**。

- 授权必须在**运行 DSH 的这台电脑**上的浏览器里完成。
- 令牌由 DSH 凭据服务保存（本机 `$DSH_HOME/.credentials.yaml`），插件不接触明文令牌。
- 想换账号或重新授权：点 **重新授权**；想断开：点 **退出登录**（删除 DSH 本地授权，艾米侧授权记录不会自动撤销）。
- 回调地址是 DSH 自带 Web 服务的回环地址（`http://localhost:<端口>` 或 `http://127.0.0.1:<端口>`），艾米 OAuth 服务已放行。如果 DSH 通过其它域名 / HTTPS 入口访问，需要把该地址加入艾米服务端 `OAUTH_REDIRECT_HOSTS`（见 `上架说明.md`）。

授权完成后，7 个工具以 `mcp__ami__*` 形式可用。默认 `toolLoading: on-demand`：系统提示词只列工具摘要，Agent 需要时用 `mcp__ami__load_tools` 加载，省 token；设为 `eager` 则每次请求都带上完整工具定义。

| 工具 | 用途 |
| --- | --- |
| `verify_company` | 企业工商信息：成立日期、注册资本、经营状态、参保人数、所属行业等 |
| `query_contact` | 企业公开联系方式：电话、邮箱 |
| `search_company` | 按名称 / 地区 / 行业模糊搜索候选企业 |
| `batch_verify` | 批量核验企业名单（最多 100 家 / 批，仅命中计费） |
| `create_export_task` | 按地区 + 行业 / 关键词创建 CSV 导出任务（可只保留有联系电话的企业） |
| `get_export_task` | 查询导出进度，获取限时下载链接 |
| `get_account_status` | 应用状态、配额与调用熟练度 |

## 试试这样问

- 「艾米，腾讯科技（深圳）有限公司的联系方式？」
- 「腾讯科技（深圳）有限公司 有多少注册资本？」
- 「艾米，导出一份深圳做机器人带电话的企业名单」
- 「贴企业名单或 XLS，艾米，核验这些公司」
- 「帮我查一下这三家供应商的成立时间、注册资本和经营状态，放在一张表里对比」

## 配置

在 `cordis.patch.yml` 里按行 id `yellowurl-ami` 覆盖配置：

```yaml
- id: yellowurl-ami
  config:
    url: https://api.yellowurl.cn/mcp
    toolLoading: on-demand
```

| 字段 | 默认值 | 含义 |
| --- | --- | --- |
| `url` | `https://api.yellowurl.cn/mcp` | 远程 MCP 端点（改 URL 后已保存的授权会因绑定不匹配而需要重新连接） |
| `toolLoading` | `on-demand` | `on-demand` 按需加载工具；`eager` 每次请求发送全部工具定义 |

## 备选：用 AppKey 接入（不使用插件 / 不支持 OAuth 的环境）

在 DSH 的 **设置 → MCP**（或启用实验性「连接器」标签后，**插件 → 连接器 → 添加 MCP 服务器**）添加一个远程服务器：

| 字段 | 值 |
| --- | --- |
| 名称 | `ami` |
| 传输 | Streamable HTTP |
| URL | `https://api.yellowurl.cn/mcp` |
| 认证 | Bearer 令牌：`<AppKey>:<AppSecret>`（或请求头 `X-App-Key` / `X-App-Secret`） |

AppKey / AppSecret 获取：打开 <https://agent.yellowurl.cn/oauth.php?action=login> 登录 → 会员中心「资金与 API」→「我的 API/MCP」→ 创建 API 应用。密钥只保存在 DSH 的凭据里，不要发到对话中。

对应 `cordis.patch.yml` 行（等价手写方式）：

```yaml
- id: mcp-ami
  name: '@deepseek-ai/dsh-mcp-client'
  config:
    serverName: ami
    transport: streamable-http
    url: https://api.yellowurl.cn/mcp
    headers:
      Authorization: !!js '`Bearer ${process.env.AMI_MCP_TOKEN}`'
```

> OAuth 与 `Authorization` 请求头不能同时配置。本插件只注册 OAuth 服务器；AppKey 方式请用上面这种自定义服务器行，不要与插件同时启用（`ami` 名称冲突）。

## 权限、外部服务与数据

- **网络**：仅访问 `https://api.yellowurl.cn`（MCP 工具调用）与 `https://agent.yellowurl.cn`（OAuth 发现、注册、授权、换取令牌、刷新）。无遥测，无其他域名。
- **本地**：不启动任何本地子进程、不写文件；授权记录由 DSH 凭据服务保存在本机。
- **账号权限**：`ami.read`（查询企业信息）、`ami.export`（导出名单），均可在授权页看到并在 DSH 中退出登录。
- **费用**：按量计费，仅成功查到企业时计费（`verify_company` / `query_contact` 0.12 元/次，`search_company` 0.02 元/次，`batch_verify` 0.12 元/条命中，导出 0.0025 元/条）；余额不足返回 `BALANCE_EMPTY`。批量找客户优先用 `create_export_task`。
- **合规**：数据仅限合法企业用途与客户自用，禁止转售、再分发或营销骚扰。工具输出为公开企业登记信息与公开联系方式，不保证实时性与完整性。

## 实现说明

- `cordis.patch.yml` 插入一行 `id: yellowurl-ami`、`name: dsh-yellowurl-ami`，包本身即 bundle 且是唯一一行。
- `lib/index.js`（源码 `src/index.ts`）**零运行时依赖**：导出 `name`、`inject: ['mcpManager', 'systemPrompt']`、`normalizeConfig(input)`、`apply(ctx, config)`（行配置在 `apply` 内校验并补默认值，不依赖 `@deepseek-ai/schemastery`，npm 安装与本地 `link:` 安装均可加载）：
  - `ctx.mcpManager.register('ami', { transport: 'streamable-http', url, oauth: { credentialKey: 'mcp-client/ami' }, toolLoading })` —— 连接、OAuth 授权、令牌刷新、退出登录全部由 DSH 的 MCP 管理器负责；
  - `ctx.systemPrompt.section({ name: 'ami', order: MCP_SERVERS, text })` —— 告诉模型 `mcp__ami__*` 来自艾米AI找客户插件，并引导「单家查询 / 批量核验 / 批量导出 / 查余额」的最省用法；
  - 若组合里有 `mcpAccounts` 服务（Web / Desktop profile 默认有），注册 **艾米AI找客户账号** 区块，支持连接、取消、重新授权、退出登录、重试。
- 在缺少 `mcpManager` 的 profile（如 `headless`）中插件不会激活，启动日志会提示缺少服务。

## 实机验证（DSH 0.3.0-rc.5 · 2026-12-26）

在真实 DSH Web（`web` profile）上以 `link:` 安装跑通：插件加载运行中 → 点「连接艾米AI找客户」→ DSH 动态注册 `client_id` 并打开艾米授权页（品牌行 `DeepSeek Harness → Y 艾米AI找客户`）→ 浏览器登录同意 → 回跳 `http://127.0.0.1:<端口>/mcp/oauth/callback/<sha256>` → 账号区块「已连接」→ 对话中 `mcp__ami__load_tools` + `mcp__ami__get_account_status` / `mcp__ami__verify_company` / `mcp__ami__query_contact` 真实返回数据 → 退出登录与重新连接正常。详见 [`self-test-report.md`](self-test-report.md)。

**Gitee 索引安装也已实测（2026-12-26）**：卸载本地插件后，在 DSH 插件页 → **实验性插件** 开启 **自定义插件索引** → **发现** → **添加索引源** 填 `git+https://gitee.com/gitee0001/dsh-yellowurl-ami.git` → 搜到「艾米AI找客户」（分类 集成与连接 / 办公与文档）→ **安装**（确认框显示仓库 `https://gitee.com/gitee0001/dsh-yellowurl-ami` 与提交 `e0c0486…`）→ **立即启用** → 插件 `运行中`；之前保存的 OAuth 授权被自动复用，账号区块直接显示「已连接」，对话中 `mcp__ami__get_account_status` 正常返回。

| 插件页 · 等待浏览器确认 | 插件页 · 已连接 |
| --- | --- |
| ![等待你在浏览器中确认](docs/screenshots/plugin-waiting-browser.png) | ![已连接](docs/screenshots/plugin-connected.png) |

| 对话 · 注册资本查询 | 轨迹 · mcp__ami__ 工具调用 |
| --- | --- |
| ![对话回答](docs/screenshots/chat-verify-company.png) | ![轨迹](docs/screenshots/chat-tools.png) |

| 退出登录确认 | 发现 · 从 Gitee 索引安装确认框 |
| --- | --- |
| ![退出登录确认](docs/screenshots/plugin-signout-confirm.png) | ![发现安装确认](docs/screenshots/discover-install.png) |

## 已知限制

- 需要 DSH `0.3.0-rc.5` 及以上：更早的版本没有 MCP 管理器的 OAuth 授权与插件账号区块。
- 授权回调依赖 DSH 自带 Web 服务可用的回环地址；DSH 若以非回环域名暴露，需要服务端补充回调白名单。
- 只支持 Streamable HTTP（JSON 响应）；艾米网关不提供旧版 SSE 端点。
- 授权尝试 10 分钟过期（DSH 默认 `authorizationTimeoutMs`），过期后在插件页再点「连接艾米AI找客户」即可。
- 实机验证覆盖 `web` profile；Desktop profile 使用同一套插件代码，未单独在桌面 App 内复测。
- `search_company`、`batch_verify`、`create_export_task` / `get_export_task` 未在本次实机对话中逐一触发（与已测工具走同一 MCP 通道）。

## 分发说明

见 [`上架说明.md`](上架说明.md)：
- **国内（本仓库，Gitee）**：完整中文 README、截图、自检报告、`index.json`（DSH「发现」自定义插件索引 format 1）；用户添加索引源 `git+https://gitee.com/gitee0001/dsh-yellowurl-ami.git` 或 `dsh plugin --profile web add git+https://gitee.com/gitee0001/dsh-yellowurl-ami.git`。
- **社区市场（npm + 最小 GitHub 镜像）**：公开镜像 `https://github.com/guangmingli/dsh-yellowurl-ami` 只放英文短 README + 包内 `docs/DETAIL.zh.md`；`npm publish` 发布 `dsh-yellowurl-ami` 后进 dsh-plugin.org / dshpluginhub.ai，可中文搜索（关键词 `ami` `ima` 艾米 / 艾米AI / 艾米AI找客户 / 找客户 等）。

## License

[MIT](LICENSE) © 艾米团队
