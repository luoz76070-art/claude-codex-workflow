---
name: shijing-project
description: 诗境（Next.js 古诗词氛围站）的仓库、本机目录、测试命令、发布方式和接入进度（工作流 #8 最后一个项目，11-30 建库）
metadata:
  type: project
---

- **仓库**：GitHub `luoz76070-art/shijing`（私有），11-30 建。本机开发目录 `~/workspace/shijing`（用户 11-30 定在 ~/workspace，不放 ~/Documents：受 TCC 保护，Codex 在里面会弹授权框卡住）。`~/Documents/game` 原样留作归档和改写前的原始历史，不再在那里改。
  - 历史：本地库 `shijing-selected-corpus` 分支（82 个提交）用 filter-repo 取 `shijing/` 子目录得 62 个，服务器 IP 换成 `SERVER_IP`、家目录换成 `~`、作者统一 noreply；最后一个提交 5e80cc8 把线上源码（`output/shijing-atmosphere-ops/source`，build-TfctsWXpff2fKS）整个同步进来。
- **工作线**：`.codex-lanes/lane-1`、`lane-2`（daemon 路线不用建线程）；令牌钥匙串 `github-pat-shijing`，等用户建（只放开本仓库，权限同博客）。
- **测试命令**：Node 22.22.1（`.nvmrc`，engines 限 <23）。`npm ci`，`npm run check`（lint、typecheck、277 项测试、生产构建，11-30 本地全过），`npm run check:privacy`（公网 IP、/Users/ 路径、私钥头、令牌前缀）。CI `ci.yml`：npm ci → check:privacy → check。
- **发版**：只有用户说“发”才发。部署链（手动 Deploy 工作流 + 只能跑一个脚本的部署账号）还没做，按 #8 方案排在 12-05；在那之前上线仍走原来的手动热发布链（见 [[shijing-cloud-server]]）。发布脚本要先设环境变量 `SERVER_IP`，没设会直接退出。
- **项目规则**：热发布链、`hot/`、`hot/assets`、nginx 静态资源映射只加不删（删除陷阱见 shijing-cloud-server）。依赖要和线上镜像 64c7589 的 package-lock 一致才能只换前端；改依赖就要重建镜像（手动、单独批准）。
- **当前进度**：11-30 建库、CI、本机目录和工作线完成。遗留：npm audit 报 1 critical、7 moderate（改依赖会牵动镜像，先不动，部署链做完后单独评估）；一个测试把地址写成 `[192,0,0,1].join(".")` 躲隐私检查，可以改成在白名单里加 192.0.0.0/24。

- **分工（用户 2026-12-04 定）**：界面、视觉、动效、排版、交互体验等审美相关的工作由 Claude 自己设计和实现，不派给 Codex；Codex 只做后端和数据库（接口、数据处理、迁移、脚本、服务端测试）。前端改动若只是接线（调用新接口、类型），Claude 自己做。
