---
name: codex-max-two-threads
description: "pro20x allows at most 2 Codex session threads at a time; a third gets 429 — count verify runs and ad-hoc tests too"
metadata:
  type: feedback
---

**规则**（用户 2026-12-12 定）：Codex 的会话线程同时最多开 2 个。

**Why**：12-12 晚上的情况：
- 派活验收（verify-desktop）在 22:13 和 22:14 开了 A、B 两个会话，都成功了。
- 修复任务开第 3 个会话 C。22:17 到 22:24 之间试了 4 次（中间重启过 daemon），全部 429。
- 拿来测试的 `codex exec` 开了会话 D，也是 429。

**原因**（从 mini 的 `~/.codex/logs_2.sqlite` 查到）：
- 429 是 mini 本机的 magpie 当场返回的，在同一秒内，没有转发给上游，所以 magpie 的调用记录里看不到。用户也确认了这一点。
- 响应头里有 `x-magpie-session: <线程号>` 和 `x-should-retry: false`。
- 23:00 再试，新会话和 C 都返回 200。
- 推断：magpie 按会话号计数，同时最多 2 个。会话在最后一次请求之后还要占一段时间名额，估计 10–15 分钟。重启 Codex daemon 没用，因为计数在 magpie。
- 具体上限在 magpie 的设置界面里看。读 magpie 配置文件会被安全检查拦下，不要去读。

**How to apply**：
- 派活前数一下最近 15 分钟内用过的会话：verify-desktop、`codex exec` 测试、两条开发线、桌面端线程都算。
- 两条线并行时，不要再跑 verify-desktop 或其他测试。verify-desktop 只在 doctor 要求时跑一次，最好在派活前 15 分钟以上跑。
- 遇到 429 的判断方法：日志里出现 `x-magpie-session` 加上立即返回，就是 magpie 本地限制，不是额度用完。
- 处理办法：等 10–15 分钟后在原线程重试；或者复用最近用过的线程（job.threadId）。不要开新线程去测试，也不要重启 daemon。
- 急的活直接由 Claude 自己写，见用户 12-12 的指示。
