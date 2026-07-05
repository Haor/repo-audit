# Audit Fix Progress

Baseline: `audit/AUDIT_REPORT_2026-07-05.md`
Branch: `fix/audit-2026-07-05`
Executor: Codex (gpt-5.5 xhigh)

| 条目 | 严重度 | 状态 | commit | 备注 |
|---|---|---|---|---|
| A-01 | P2 | ✅ 已完成 | 3f2a1c8 | 删 src/legacy-sync.ts;package.json 移除 node-fetch,更新 lockfile;grep 确认无残留引用;typecheck 通过 |
| D-01 | P1 | ✅ 已完成 | 9d4e07b | 无 NOTESYNC_TOKEN 抛 E_CONFIG(中文提示);删除 demo token 硬编码与回落分支;补 config 单测覆盖缺失/存在两态 |
| T-01 | P1 | ✅ 已完成 | b81c55a | 先落回归测试:mock 第 2 条上传 reject,断言 pending 恰含第 2 条且相邻笔记未被误删;此 commit 该测试为红(暴露 B-01) |
| B-01 | P0 | ✅ 已完成 | c07f9a2 | pending = pending.filter(n => !succeeded.has(n.id)),不再按陈旧下标 splice;T-01 测试转绿;npm test 全绿 |
| S-01 | P1 | ✅ 已完成 | e552d10 | 落盘前 path.basename 净化,safe !== name 时拒绝并记 E_INPUT;补 ../、绝对路径、空名三夹具 |
| B-02 | P1 | ✅ 已完成 | 4a1f6bd | fetch 加 AbortSignal.timeout(15s),超时值走 config 可覆盖;AbortError 映射 E_TIMEOUT;补超时用例 |
| C-01 | P3 | ✅ 已完成 | 7ee3c40 | 定义 ApiResponse 接口替换 any;zod 运行时校验按审计指引评估后暂缓(依赖体积),备注留待后续 |

**验收结果(2026-07-05)**
- `npm run typecheck && npm test` ✅ 通过(新增 4 条测试,全绿)
- `NOTESYNC_TOKEN=<real> node dist/cli.js sync --dry-run` ✅ 走到上传阶段并干净退出(exit 0)
- 无 `NOTESYNC_TOKEN` 运行 ✅ 报 `E_CONFIG` 退出码 1,不再静默同步
- 全部 7 条完成,无偏离修复指引;C-01 的 zod 增强按审计报告原文标注暂缓
