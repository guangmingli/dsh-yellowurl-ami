# dsh-yellowurl-ami · Ami AI Lead Finder for DeepSeek Harness

[中文](README.md) | English

**What it gives you:** install this plugin, click **Connect Ami** once on its plugins page in DeepSeek Harness (DSH), and every conversation can use the `mcp__ami__*` tools to look up Chinese companies' registry details and public contacts, find companies by region and industry, batch-verify lists, and export CSV lead lists.

![Connect flow: plugin page → Connect Ami → browser authorization → mcp__ami__* tools](docs/preview.svg)

| Item | Value |
| --- | --- |
| Package | `dsh-yellowurl-ami` |
| Version | `1.0.0` |
| Category | Integration & Connectors (integration) |
| Profiles | `web`, `desktop` (needs `mcpManager` and `systemPrompt` services) |
| Compatibility | DeepSeek Harness `>=0.3.0-rc.5 <0.4.0` |
| Auth | OAuth 2.0 — dynamic client registration + PKCE S256, handled by DSH's MCP manager |
| Remote service | `https://api.yellowurl.cn/mcp` (Streamable HTTP); authorization server `https://agent.yellowurl.cn` |
| License | [MIT](LICENSE) |

## Install

From the Gitee repository (use `desktop` instead of `web` for the Desktop app):

```sh
dsh plugin --profile web add git+https://gitee.com/gitee0001/dsh-yellowurl-ami.git
dsh plugin --profile desktop add git+https://gitee.com/gitee0001/dsh-yellowurl-ami.git
```

Or from inside DSH: enable **Custom plugin indexes** under **Plugins → Experimental plugins**, then in **Plugins → Discover → Add index source** add `git+https://gitee.com/gitee0001/dsh-yellowurl-ami.git` and install **Ami AI Lead Finder** from the Discover tab.

## Connect

1. Open **Plugins → Ami AI Lead Finder** in DSH.
2. In the **Ami account** section, choose **Connect Ami**.
3. Sign in to your Ami account in the browser and approve the `ami.read` (company lookup) and `ami.export` (list export) scopes.
4. The callback page confirms DSH received the authorization; back in DSH the section shows **Connected**.

Tools then appear as `mcp__ami__*`. With the default `toolLoading: on-demand` the system prompt lists tool summaries and each agent loads the ones it needs with `mcp__ami__load_tools`.

The OAuth callback is DSH's own loopback web origin (`http://127.0.0.1:<port>/mcp/oauth/callback/<sha256>`), which the Ami authorization server already allows. If DSH is exposed through another hostname or HTTPS origin, add it to the server's `OAUTH_REDIRECT_HOSTS`.

## Tools

`verify_company`, `query_contact`, `search_company`, `batch_verify`, `create_export_task`, `get_export_task`, `get_account_status`.

## AppKey fallback (without the plugin / without OAuth)

Add a custom Streamable HTTP MCP server named `ami` pointing at `https://api.yellowurl.cn/mcp` with Bearer token `<AppKey>:<AppSecret>` (or headers `X-App-Key` / `X-App-Secret`). Get keys at <https://agent.yellowurl.cn/oauth.php?action=login> → Member Center → Funds & API → My API/MCP. Do not enable both the plugin and an `ami` custom server: the server name `ami` must be unique.

## Permissions and external services

- Network: only `https://api.yellowurl.cn` (MCP calls) and `https://agent.yellowurl.cn` (OAuth discovery, registration, authorization, token exchange and refresh). No telemetry.
- Local: no child processes, no files written; the grant is stored by DSH's credentials service on this machine.
- Billing is per successful company lookup; for bulk leads prefer `create_export_task`.

## Implementation

`cordis.patch.yml` inserts one row `id: yellowurl-ami`, `name: dsh-yellowurl-ami`. `lib/index.js` has **no runtime dependency**: it exports `name`, `inject: ['mcpManager', 'systemPrompt']`, `normalizeConfig(input)` and `apply(ctx, config)`, which calls `ctx.mcpManager.register('ami', { transport: 'streamable-http', url, oauth: { credentialKey: 'mcp-client/ami' }, toolLoading })`, adds a system-prompt guidance section, and — when `mcpAccounts` is present — registers the Plugins page account block.

Verified end to end on DSH 0.3.0-rc.5 (`web` profile, 2026-12-26): install → connect → OAuth consent → `mcp__ami__load_tools` + `mcp__ami__get_account_status` / `verify_company` / `query_contact` in a conversation → sign-out and reconnect. See [`self-test-report.md`](self-test-report.md) and `docs/screenshots/`.

## License

[MIT](LICENSE) © 艾米团队
