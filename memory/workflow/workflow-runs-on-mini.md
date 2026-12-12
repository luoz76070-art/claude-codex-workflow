---
name: workflow-runs-on-mini
description: "Since 2026-12-12 the Codex delegation workflow runs on the Mac mini; the Air's Codex is out of the workflow"
metadata:
  type: project
---

**规则**：2026-12-12 起，派活、开发线、合并、测试都在 **Mac mini** 上做（从 Air 用 `ssh macmini` 进去）。Air 上的 Codex 不再参与这个工作流，用户可以在 Air 上单独用它，也可以让 Air 上的 CC Desk 控制它。

**Why**：用户要把 mini 做成中枢、给 Air 减负。

**How to apply**：
- 用 `ssh macmini 'zsh -ls'` 跑脚本，才会加载登录 PATH（codex 在 ~/.npm-global/bin）。脚本里凡是会读 stdin 的命令都要加 `</dev/null`，比如 `codex`、`claude -p`、`adb shell`、嵌套 ssh。
- **模型名**：mini 直连 magpie，用 `pro20x/gpt-6.3-astra`，不带 `ccs-`。`ccs-` 只在经 CC Switch 时用。mini 上没有 CC Switch，pro20x 报 429 时问用户怎么办。
- **令牌**：ssh 会话读不到 mini 的登录钥匙串。
  - 开发线用的细粒度令牌放在 `~/.config/codex-lanes/<service>`，权限 600。`lanes/bin/lane-token` 先查钥匙串，再查这个文件。
  - Claude 自己用的 gh 令牌在 `~/.config/gh/hosts.yml`（`--insecure-storage`）。
- **daemon**：`codex app-server daemon start` 起的托管 daemon。重启后如果 doctor 报没有 daemon，就再 start 一次。
- **其他差异**：
  - `config.json` 里 `gitProxy` 和 `ccSwitchProxy` 是 null，因为 mini 的 Clash 是 TUN 模式，不用 7897。
  - mini 的 `config.toml` 全局放开了 RTK 数据目录的写权限，verify-desktop 已把它算作允许范围。
