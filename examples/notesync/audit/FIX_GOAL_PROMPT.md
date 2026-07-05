修复 audit/AUDIT_REPORT_2026-07-05.md 里的所有问题,遵循以下规范:

- 决策:需要拍板方向的条目以 audit/DECISIONS.md 为准(A-01 删除、D-01 硬报错);
  未列出的按审计报告「修复指引」的推荐方案执行。
- 分支:git checkout -b fix/audit-2026-07-05,按批次①-④ 推进,一个审计条目一个 commit。
- 批次:
  ① 决策前置:A-01(删 legacy-sync.ts + node-fetch)、D-01(无 token 硬报错)
     —— 先落这两条改代码形态的裁决,后续修复以「无 demo 分支」为基准。
  ② P0:B-01(改用 filter 重建 pending,不按下标 splice)
     —— 先补 T-01 让重试测试红,再改 B-01 转绿。
  ③ P1:S-01(basename 净化路径)、B-02(fetch 加 AbortSignal 超时)、T-01(重试路径回归测试)
  ④ P3:C-01(client.ts 响应体去 any,定义 ApiResponse)
- 进度:在 audit/FIX_PROGRESS.md 维护表格(条目 / 严重度 / 状态 / commit / 备注),
  每处理一条就更新;偏离修复指引要在备注写明理由。
- 流程:按 file:line 定位(行号可能漂移,以代码特征为准);每个 P0/P1 修复附带回归测试;
  修完跑相关 typecheck/test 通过再进下一条。
- commit:Conventional Commits,如 fix(sync): 按 id 过滤重建重试队列避免误删相邻笔记 [B-01],
  body 用中文说明为什么这么改,一个 commit 只做一件事。
- 验收(全部完成后):
  - npm run typecheck && npm test 通过;
  - 一次 NOTESYNC_TOKEN=<real> node dist/cli.js sync --dry-run 能走到上传阶段并干净退出;
  - 无 NOTESYNC_TOKEN 时运行报 E_CONFIG 而非静默同步(验证 D-01)。
  不得删测试。
