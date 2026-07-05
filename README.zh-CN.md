# repo-audit

[![skills.sh](https://skills.sh/b/Haor/repo-audit)](https://skills.sh/Haor/repo-audit)

一个把「审计代码库 → 拍板决策 → 交接修复」三阶段流程 SOP 化的 skill。它把一句含糊的「找出所有问题」prompt,变成一份结构化审计报告、一份只有人能拍板的决策记录,以及一份可直接交给另一个修复 agent 执行的 goal prompt——那个 agent 不需要看到你原来的会话,就能开工。

[English](README.md) | 简体中文

## 唯一铁律

**审计与修复永不在同一趟里发生。** 审计阶段只读代码、写发现,不改任何东西;修复阶段稍后单独跑,只依据报告本身。正是这一分离让产出可审计:报告自带证据链,交接 prompt 让一个全新的 agent 在零共享上下文下就能行动。

## 为什么需要它

像「深度扫描此仓库,找出所有性能 / 安全 / 规范 / 架构问题,输出详细清单」这样的 prompt,产出的是一大段难以落地的散文;而报告写完后,还得有人把它翻译成给修复者的具体工单。这个 skill 让这两步都可复现:

- 报告遵循固定的单条格式——**编号 · 严重度 · `file:line` · 带证据链的分析 · 修复指引 · 工作量估计**——任意 agent 都能挑起任意一条独立开工。
- 需要人拍板的决策(删还是留、引不引依赖、破坏性变更)被抽进独立的 `DECISIONS.md`,skill 会**停下等你裁决**,再生成修复工单。
- 修复 goal prompt 编码了批次规划、真实验收命令、一条发现一个 commit 的纪律,以及一张实时进度表——正是修复 agent 需要的契约。

## 仓库内容

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 三阶段流水线、入口、收口条件、红线。 |
| `templates/audit-report.md` | 报告骨架、严重度定义(P0–P3,唯一来源)、单条写作纪律。 |
| `templates/fix-goal-prompt.md` | goal prompt 模板(含两条不可协商的红线)+ 空的 `FIX_PROGRESS.md` 表。 |
| `examples/` | 一个跨模型端到端走查——**Fable 跑审计,Codex 开 goal 处理清单**——含真实 `audit/` 产物。见 [examples/README.md](examples/README.md)。 |

一次审计产出的全部文件落在目标仓库的 `audit/` 目录:

```
audit/
├── AUDIT_REPORT_<YYYY-MM-DD>.md   # 阶段① — 交你审阅
├── DECISIONS.md                   # 阶段② — 骨架 → 你的裁决
├── FIX_GOAL_PROMPT.md             # 阶段③ — 给修复 agent 的工单
└── FIX_PROGRESS.md                # 阶段③ — 实时状态表
```

## 核心理念

- **七个维度,收口穷尽。** 正确性 · 安全 · 性能 · 架构 · 规范 · 测试 · 配置/文档。每个维度要么产出发现,要么显式标注「已扫,无发现」——收口条件可核对,agent 无法悄悄提前收工。
- **要证据链,不要感觉。** 每条发现指名调用路径与复现条件。不写「可能」「似乎」——不确定就去读代码确认。
- **真实验收命令。** 阶段①读 `package.json` / `pyproject.toml` / `Cargo.toml` / CI 配置,摸清项目**真实的** typecheck / test / build 命令,它们就是验收基线,绝不臆造。
- **中间有一道人工闸门。** 你没裁决完待决项之前,skill 不会生成修复工单。
- **任意入口。** 已有报告?说「基于这份报告生成 goal prompt」,直接跳到阶段③。

## 示例

[**examples/**](examples/) 用两个模型把整条流水线端到端走一遍——Fable 跑审计,你在决策闸门拍板,然后 Codex 执行生成的 goal prompt 并填进度表。示例目标是一个小型 TypeScript CLI,每个阶段的真实产物文件都在里面,你能直接看到一次审计到底产出什么。

## 安装

**CLI(推荐)**——支持 Claude Code、Codex、Cursor 等 70+ agent:

```bash
npx skills add Haor/repo-audit
```

**手动**——clone 到你的 agent skills 目录:

```bash
git clone https://github.com/Haor/repo-audit ~/.claude/skills/repo-audit
```

## 使用

装好后,当你让 agent 深度审计 / 扫描仓库找问题,或把已有审计报告转成修复 goal prompt 时,skill 会自动触发。也可以按名调用(`/repo-audit`)。

典型流程:

1. *「深度审计这个仓库,输出问题清单。」* → 产出 `AUDIT_REPORT_<日期>.md`,然后停在决策闸门,给出按严重度的摘要。
2. 你裁决待决项。
3. skill 写出 `FIX_GOAL_PROMPT.md` + 空的 `FIX_PROGRESS.md`,再问你交给谁执行——本会话、派发给别的 agent、还是你自己拿去别处。

## 许可

MIT —— 见 [LICENSE](LICENSE)。
