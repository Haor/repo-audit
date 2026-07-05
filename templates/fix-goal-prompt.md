# 修复 goal prompt 模板(FIX_GOAL_PROMPT.md)

生成时把所有 `<>` 占位替换为该仓库的真实值(验收命令来自阶段①第2步摸清的技术栈,
批次来自条目依赖分析)。**禁止留任何占位符交付**。

```markdown
修复 audit/AUDIT_REPORT_<YYYY-MM-DD>.md 里的所有问题,遵循以下规范:

- 决策:需要拍板方向的条目以 audit/DECISIONS.md 为准;未列出的按审计报告
  「修复指引」的推荐方案执行。
- 分支:git checkout -b fix/audit-<YYYY-MM-DD>,按批次①-<n> 推进,
  一个审计条目一个 commit。
- 批次:
  ① <前置决策类条目,如「移除 mock 模式」——后续条目以其形态为基准>
  ② <全部 P0,按依赖顺序列出条目号>
  ③ <P1 …>
  ④ <同模块可打包处理的 P2 …>
  ⑤ <P3 卫生批 …>
- 进度:在 audit/FIX_PROGRESS.md 维护表格(条目 / 严重度 / 状态 / commit / 备注),
  每处理一条就更新;偏离修复指引要在备注写明理由。
- 流程:按 file:line 定位(行号可能漂移,以代码特征为准);每个 P0/P1 修复附带
  回归测试;修完跑相关 typecheck/test 通过再进下一条。
- commit:Conventional Commits,如 <fix(scope): 中文标题 [条目号]>,
  body 用中文说明为什么这么改,一个 commit 只做一件事。
- 验收(全部完成后):
  <逐条列出真实命令,如 npm run typecheck && npm test;
   pytest core -q;cargo clippy -- -D warnings;
   以及一条端到端冒烟,如「一次无 key 的 headless 解析能走到 LLM 调用阶段」>
  不得删测试。
```

## 同时创建 FIX_PROGRESS.md(空表)

```markdown
# Audit Fix Progress

Baseline: `audit/AUDIT_REPORT_<YYYY-MM-DD>.md`
Branch: `fix/audit-<YYYY-MM-DD>`

| 条目 | 严重度 | 状态 | commit | 备注 |
|---|---|---|---|---|
```

## 定制要点

- **批次①放前置决策**:先执行会改变代码形态的裁决(删模式、删死代码),
  避免后续条目修在即将被删的代码上。
- **验收要有一条端到端冒烟**,不能只有 typecheck/test——这是防「测试全绿但功能坏死」的兜底。
- 若仓库有进行中的并行改动,把报告「协调约束」原样搬进 prompt。
- 派发给 Codex 时:遵守目标项目 CLAUDE.md 的 Codex 调用约定(如走 /codex:rescue、
  模型档位);prompt 原文传递,不要转述压缩。
