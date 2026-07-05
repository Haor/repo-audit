# 示例:Fable 跑审计,Codex 开 goal 处理清单

一个跨模型的端到端走查,展示 `repo-audit` 的完整三阶段。示例目标是一个虚构的小型 TypeScript CLI **`notesync`**(把本地 markdown 笔记同步到远端服务)。所有产物在 [`notesync/audit/`](notesync/audit/),可直接点开看真实输出长什么样。

> A cross-model, end-to-end walkthrough: **Fable audits, Codex fixes.** The illustrative target is a fictional TypeScript CLI. All artifacts live in [`notesync/audit/`](notesync/audit/).

## 为什么要跨模型

审计和修复是两种不同的活。审计要**广度 + 怀疑**——把整个仓库扫一遍,对每个可疑点持证据要求;修复要**深度 + 纪律**——按批次逐条改、每条配回归测试、跑验收。让审计方(这里是 Fable)不经手修复,产出的报告才必须自带足够上下文,让一个全新的执行方(这里是 Codex)零共享记忆就能开工——这正是 skill「审计与修复严格分离」铁律的实际收益。

## 阶段 ① — Fable 跑审计

用户对 Fable 发起:

> 深度扫描此仓库,找出所有能发现的性能、安全、代码规范和代码架构问题,最后输出一份详细清单文档,以供我审计并交由其他 agent 修复。

Fable 走 skill 阶段①:定基线(commit `a1b9f02`)→ 读 `package.json` 摸清验收命令(`npm run typecheck && npm test`)→ 七维度逐文件扫 → 产出 **[`AUDIT_REPORT_2026-07-05.md`](notesync/audit/AUDIT_REPORT_2026-07-05.md)**。

扫出 7 条,分布:

| 严重度 | 条目 |
|---|---|
| P0 | B-01 并发上传按陈旧下标 splice → 静默丢笔记 |
| P1 | B-02 fetch 无超时 · S-01 pull 路径穿越 · D-01 demo token 静默回落 · T-01 重试路径零测试 |
| P2 | A-01 死代码 legacy-sync.ts |
| P3 | C-01 响应体用 any |

注意 B-01 那条的分析里给了**证据链**(「≥2 条上传在同一 tick settle 时,前一个 splice 让数组左移,后一个按旧下标删掉相邻笔记」),而不是一句「splice 有风险」。这是让 Codex 后面能独立判断、不误判为误报的关键。

## 阶段 ② — 决策闸门,用户拍板

报告里有两条需要人拍板,Fable **停下**,把摘要呈给用户并列出待决项。用户裁决后回填 **[`DECISIONS.md`](notesync/audit/DECISIONS.md)**:

- **A-01** 死代码 → **删除**(连带移除 `node-fetch` 依赖)
- **D-01** 无 token 行为 → **硬报错**,不保留 demo 回落

这一步不能省:「删还是留」「静默回落还是硬报错」是产品方向,不是 Fable 能替用户定的。裁决定了代码形态,直接影响后面批次怎么排。

## 阶段 ③ — 生成 goal prompt,交给 Codex

Fable 按裁决生成 **[`FIX_GOAL_PROMPT.md`](notesync/audit/FIX_GOAL_PROMPT.md)** 和空的进度表。关键定制:

- **批次①放决策前置**:先落 A-01/D-01(改代码形态),后续条目以「无 demo 分支」为基准,避免修在即将被删的路径上。
- **B-01 前置 T-01**:先补重试测试让它红,再改 B-01 转绿——测试驱动,防「改完看不出到底修没修好」。
- **验收含端到端冒烟**:不只 typecheck/test,还要 `sync --dry-run` 真能走到上传阶段、无 token 时真报 `E_CONFIG`。

生成后 Fable 问「交给谁执行」,用户选**派发 Codex**。goal prompt 原文传给 Codex(不转述压缩)。

### Codex 执行

Codex 拿到 goal prompt,`git checkout -b fix/audit-2026-07-05`,按批次①→④ 推进,一条一个 commit,每处理一条就更新 **[`FIX_PROGRESS.md`](notesync/audit/FIX_PROGRESS.md)**:

```
A-01 ✅ 3f2a1c8   删死代码 + node-fetch
D-01 ✅ 9d4e07b   无 token 抛 E_CONFIG,删 demo 回落
T-01 ✅ b81c55a   先落重试回归测试(此 commit 为红,暴露 B-01)
B-01 ✅ c07f9a2   filter 按 id 重建 pending,T-01 转绿
S-01 ✅ e552d10   basename 净化路径 + 三夹具
B-02 ✅ 4a1f6bd   fetch 加 AbortSignal 超时
C-01 ✅ 7ee3c40   ApiResponse 替换 any(zod 按指引暂缓)
```

全部完成后跑验收:`npm run typecheck && npm test` 绿、`sync --dry-run` 干净退出、无 token 报 `E_CONFIG`。7 条无偏离,C-01 的 zod 增强按审计报告原文标注暂缓——**偏离/暂缓都在备注写明理由**,符合 goal prompt 纪律。

## 这个例子演示了什么

- **报告是唯一上下文**:Codex 从没看过 Fable 的会话,靠 `file:line` + 证据链 + 修复指引就独立修完。
- **人工闸门在中间**:方向问题(删/留、报错/回落)由用户拍板,不被任一模型擅自决定。
- **批次有依赖意识**:决策前置、测试先行,不是简单按严重度排。
- **验收兜到功能**:端到端冒烟 + 反向验证(无 token 必须报错),防「测试全绿但功能坏死」。
