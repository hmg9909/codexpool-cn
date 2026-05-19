# CodexPool CN

CodexPool CN 是 CodexPool 的公开下载仓库，只用于发布 macOS 安装包和校验文件。

这个仓库不包含源码、不包含账号文件、不包含数据库、不包含任何 OAuth token。源码和开发记录保留在私有仓库中，公开用户只需要从 Releases 下载 DMG 安装包。

## 下载

最新版下载：

[CodexPool 最新版本](https://github.com/hmg9909/codexpool-cn/releases/latest)

安装方式：

1. 下载 `CodexPool-x.x.x.dmg`
2. 打开 DMG
3. 将 `CodexPool.app` 拖到 `/Applications`
4. 启动后在 macOS 菜单栏使用

如需校验文件完整性，可同时下载 `.sha256` 文件，并执行：

```bash
shasum -a 256 -c CodexPool-x.x.x.dmg.sha256
```

## 这个改版做了什么

CodexPool CN 面向中文用户和 macOS 本地使用场景，主要改动包括：

- macOS 一体化应用包：前端、后端、Node 运行时打包进 `CodexPool.app`
- 菜单栏额度监控：在 macOS 右上角显示当前 Codex 账号 5h 剩余额度
- 菜单栏弹窗：展示账号 5h / 7d 剩余额度、总 Token、费用估算和一键切换
- 完整页面内置到桌面应用中，不再依赖手动打开浏览器
- Codex 当前登录态同步：读取本机 `~/.codex/auth.json` 并同步到账号池
- Codex 账号切换：通过替换 `~/.codex/auth.json` 切换当前 Codex 登录账号
- Least Used 策略优化：优先选择 7d 剩余多且 5h 剩余足够的账号
- CPA JSON 导入：支持文件拖入、多个文件、路径导入和直接粘贴 CPA JSON 内容
- CPA JSON 导出：支持把当前 Codex 登录态导出为 CPA 格式
- 本机凭证目录迁移修复：跨电脑迁移时自动修复旧绝对路径
- 失效凭证管理：支持批量删除本地失效凭证，并保护当前 Codex 正在登录的账号
- 额度刷新频率降低：减少无意义轮询，降低账号风控风险

## 重要说明

- 这个软件会读取和写入本机 `~/.codex/auth.json`，这是 Codex 当前登录态文件。
- 账号凭证保存在本机 `~/Library/Application Support/CodexPool/accounts`。
- 没有 `refresh_token` 的 CPA 文件只能作为短期凭证使用，可能可以查额度，但不一定能稳定登录 Codex。
- 本仓库只发布安装包，不提供账号、不提供 token、不提供第三方登录服务。
- 本项目不是 OpenAI 官方产品，也不隶属于 OpenAI。

## 致谢

本改版基于开源项目 [heyuqiu2023/CodexPool](https://github.com/heyuqiu2023/CodexPool) 继续开发。感谢原作者和原项目提供的账号池管理基础能力。

同时感谢 OpenAI Codex / ChatGPT 生态中的相关工具和社区资料，本项目只是围绕本地 Codex 登录态管理做的桌面化和中文场景增强。

## 仓库用途

这个仓库只用于：

- 公开下载 CodexPool CN 的 DMG 安装包
- 保存每个版本的 `.sha256` 校验文件
- 为软件内“检查更新”提供公开 Release 源

这个仓库不会用于：

- 存放源码
- 存放用户账号
- 存放 OAuth token
- 存放本地数据库
- 存放测试数据

## 维护发布规则

CodexPool CN 是软件内更新使用的公开 Release 源。每次私有源码仓库发布新版本后，必须同步在本仓库创建同版本 Release。

固定规则：

1. 私有源码仓库 `hmg9909/CodexPool` 发布 `vX.Y.Z`。
2. 本仓库 `hmg9909/codexpool-cn` 也必须发布同一个 `vX.Y.Z`。
3. 两边上传同一份 `CodexPool-X.Y.Z.dmg` 和 `CodexPool-X.Y.Z.dmg.sha256`。
4. 本仓库的最新版本必须设为 Latest。
5. 发布后必须在本机 CodexPool 里通过“检查更新”从本仓库拉取更新，确认公开下载链路有效。
6. 更新验证时必须确认本机账号目录和 Codex 登录态没有被修改：

```text
~/Library/Application Support/CodexPool/accounts
~/.codex/auth.json
```

## 历史版本

所有历史版本请查看：

[Releases](https://github.com/hmg9909/codexpool-cn/releases)
