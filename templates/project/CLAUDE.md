<!-- 项目级规则（Mac 本地）。11-17 从远端全局 CLAUDE.md 移到这里；不要再往远端服务器写全局规则。 -->

# 跨会话入口：Claude 控制 Codex 与接管 GitHub

**什么时候适用**：用户要你把任务派给 Codex、接管或操作某个 GitHub 仓库、处理 Codex 额度或渠道、继续 MobiCodex 这类项目时。其他任务忽略这一节。
**只适用于设备是用户这台 Mac 的会话**（家目录里有 `~/workspace/claude-codex-workflow`）。设备是 Windows 或别的电脑时，那边没有 Codex 桌面端和这个库，不要套用；用户要在那边用，先问他。

## 1. 先接手

通过本会话的 device-script 在 Mac 上执行 `cd ~/workspace/claude-codex-workflow && git pull --ff-only`，读 `README.md` 和 `docs/handoff.md`，按“新会话接手步骤”做（自检、导入记忆、定时任务）。
这个私有库（luoz76070-art/claude-codex-workflow）是这套流程的唯一主副本：脚本直接从那里运行，改了要提交推送。

## 2. 用在哪个项目

- **项目已在库的 `config.json` 里**（mobicodex、recruitment-suite、blog、animal-world-cup、obsidian 等）：自检用 `node scripts/doctor.cjs --dir <会话的项目目录>`（或 `--project <名字>`），再读 `~/workspace/hub-context/memory/projects/<名字>/` 里这个项目自己的规则。
- **新项目**：按 `docs/new-project.md` 接入，默认和 MobiCodex 完全一致（用户 2026-11-15 定），不用再问：
  1. 用到最高一级：Codex 在两条工作线里自己提交、推 `codex/*`、开 PR；你审查、合并 main、改 CI。只需要请用户为这个仓库建一个细粒度令牌存进钥匙串。不用再建 Codex 线程：桌面端 26.1117 起派活走 daemon 路线，每个任务在这个项目的 `lane-N` 里新开线程；不往 MobiCodex 或别的项目的线程里派活。
  2. 发版由你（Claude）来做，触发条件和现在一样：用户明确说“发”。
  3. 仓库公开还是私有不用问，用 `gh repo view <owner>/<repo> --json visibility` 查；公开的要做隐私扫描。
  然后在 `config.json` 加一项，在 `~/workspace/hub-context/memory/projects/<名字>/` 写这个项目的发版方式、测试命令等，提交推送。
- 项目特有的规则写进库的 `~/workspace/hub-context/memory/projects/<名字>/`，不要写进这个文件。
- 新项目只沿用 MobiCodex 的**工作模式**，不承接它的记忆：会话的项目目录对不上 `config.json` 里的项目时，只导入通用规则（`memory-sync.sh … pull` 不带项目），不要导入 `~/workspace/hub-context/memory/projects/mobicodex/`。

<!-- hub-context:begin 自动生成：通用规则的唯一源头是私有中枢仓库 ~/workspace/hub-context/AGENTS.md，由 ~/workspace/hub-context/tools/sync-entries.py 写进来。不要手改这一段。 -->
（在 Mac 上运行 `~/workspace/hub-context/tools/sync-entries.py` 后，这里会填入所有项目都要守的规则和回答方式。）
<!-- hub-context:end -->
