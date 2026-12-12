---
name: codex-max-two-threads
description: "pro20x allows at most 2 Codex session threads at a time; a third gets 429 — count verify runs and ad-hoc tests too"
metadata:
  type: feedback
---

**规则**（用户 2026-12-12 定）：Codex 的会话线程同时最多开 2 个。

**Why**：pro20x 上游只允许 2 个会话。12-12 晚上的情况：
- 派活验收（verify-desktop）连开了 2 个新线程；
- 修复任务开第 3 个线程，连续 3 次 429，提示 "exceeded retry limit"，看起来像额度用完，其实不是；
- 我拿来测试的 `codex exec` 也算一个线程。

**How to apply**：
- 派活前数一下最近在用的线程：verify-desktop、`codex exec` 测试、两条开发线、桌面端里开着的线程都算。
- 两条线并行时，就不要再跑 verify-desktop 或其他测试。
- verify-desktop 只在 doctor 要求时才跑，一次就够，不要连跑。
- 遇到 429，先查线程数，不要再开新线程去测试。
- 可以重启 mini 的 daemon，卸掉已加载的线程：`codex app-server daemon restart`，前提是确认没有任务在跑。之后在原线程上重试。
- 还不行就问用户，因为 Air 和桌面端开着的线程也可能占名额。
