# 审计待决项裁决

> 配套 `AUDIT_REPORT_2026-07-05.md`。fix agent 遇到需要方向拍板的条目,以本文件为准;
> 未列出的一律按审计报告的「修复指引」推荐方案执行。

## A-01 — 删除死代码 `legacy-sync.ts` → **删除**
- v2 的 `sync.ts` 已完全取代,无调用者,还拖着废弃的 `node-fetch` 依赖。
- 执行:删 `src/legacy-sync.ts`,从 `package.json` dependencies 移除 `node-fetch`,`npm install` 更新 lockfile。

## D-01 — 未设 token 的行为 → **硬报错(去掉 demo 回落)**
- demo 回落是数据泄露/覆盖的直接成因,默认静默连公共账号不可接受。
- 执行:`NOTESYNC_TOKEN` 未设时抛 `E_CONFIG`(中文提示「未配置 NOTESYNC_TOKEN,请设置后重试」),**不**保留任何 demo 分支、不加 `--demo` flag(demo 场景让用户自己设一个 demo token 即可,不进代码)。
- 联动:此项定了「无 token 即报错」的形态,B-01/S-01 等修复不再考虑 demo 服务端路径。
