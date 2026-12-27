# Changelog

## [1.0.1] - 2026-12-27

- `package.json` 的 `description` 改为详细中文简介（在 DSH「添加插件 → 已安装」完成弹窗与 npm 页面显示），关键词与代码不变。

## [1.0.0] - 2026-12-26

- 首个版本：DeepSeek Harness（DSH）连接器插件「艾米AI找客户」。
- 以 OAuth 2.0（动态客户端注册 + PKCE S256）接入远程 MCP `https://api.yellowurl.cn/mcp`，授权与令牌保存在 DSH 凭据服务，无需手工填写 AppKey。
- 通过 `ctx.mcpManager.register('ami', …)` 注册服务器，工具以 `mcp__ami__*` 出现在对话中，默认 `toolLoading: on-demand`。
- 通过 `ctx.mcpAccounts` 在插件页显示「艾米AI找客户账号」区块（连接 / 取消 / 退出登录 / 重试），支持 DSH 0.3.0-rc.5 的 Web 与 Desktop profile。
- 在系统提示词中注入工具命名与用法引导（先导出再核验最省调用、合规提示）。
- 零运行时依赖：行配置在 `apply()` 内经 `normalizeConfig()` 校验（不依赖 `@deepseek-ai/schemastery`），npm 安装与本地 `link:` 安装均可加载。
- 已在 DSH 0.3.0-rc.5 实机验证：插件加载、OAuth 授权、`mcp__ami__load_tools` / `get_account_status` / `verify_company` / `query_contact` 调用、退出登录与重新连接（见 `self-test-report.md` 与 `docs/screenshots/`）。
- 分发改为国内：Gitee 源码仓库安装（`dsh plugin --profile web add git+https://gitee.com/gitee0001/dsh-yellowurl-ami.git`）+ 仓库根目录 `index.json`（DSH「发现」自定义插件索引 format 1）；不发布到境外 npm / GitHub 社区 Hub。
