# repo-audit

[![skills.sh](https://skills.sh/b/Haor/repo-audit)](https://skills.sh/Haor/repo-audit)

A three-stage SOP skill for auditing a codebase and handing the fixes off to another agent — **audit → decide → fix-handoff**. It turns a fuzzy "find all the problems" prompt into a structured audit report, a decision log for the calls only a human can make, and a ready-to-run goal prompt that a separate fixing agent can execute without ever seeing your original session.

English | [简体中文](README.zh-CN.md)

## The one rule

**Auditing and fixing never happen in the same pass.** The audit stage reads code and writes findings — it changes nothing. The fix stage runs later, from the report alone. This separation is what makes the output auditable: a report that carries its own evidence chain, and a handoff prompt that a fresh agent can act on with zero shared context.

## Why this exists

Prompts like *"deeply scan this repo, find every performance / security / style / architecture problem, output a detailed checklist"* produce a wall of prose that's hard to act on. And once the report exists, someone still has to translate it into a concrete work order for whoever fixes it. This skill makes both steps repeatable:

- The report follows a fixed per-finding shape — **ID · severity · `file:line` · analysis with an evidence chain · fix guidance · effort estimate** — so any agent can pick up any single finding and start.
- The decisions that need a human (delete vs. keep, add a dependency, breaking changes) get pulled into a separate `DECISIONS.md` and the skill **stops for your ruling** before generating the fix order.
- The fix goal prompt encodes batching, real acceptance commands, one-commit-per-finding discipline, and a live progress table — the exact contract a fixing agent needs.

## What's inside

| File | Purpose |
|---|---|
| `SKILL.md` | The three-stage pipeline, entry points, closing criteria, and red lines. |
| `templates/audit-report.md` | Report skeleton, severity definitions (P0–P3, single source of truth), and the finding-writing discipline. |
| `templates/fix-goal-prompt.md` | The goal-prompt template (with the two non-negotiable red lines) plus the empty `FIX_PROGRESS.md` table. |
| `examples/` | A full cross-model walkthrough — **Fable audits, Codex fixes** — with real `audit/` artifacts. See [examples/README.md](examples/README.md). |

Everything an audit run produces lands in the target repo's `audit/` directory:

```
audit/
├── AUDIT_REPORT_<YYYY-MM-DD>.md   # stage ① — for you to review
├── DECISIONS.md                   # stage ② — skeleton → your rulings
├── FIX_GOAL_PROMPT.md             # stage ③ — the work order for the fixing agent
└── FIX_PROGRESS.md                # stage ③ — live status table
```

## Core ideas

- **Seven dimensions, exhaustively closed.** Correctness · Security · Performance · Architecture · Conventions · Tests · Config/Docs. Each dimension must either produce findings or be explicitly marked "scanned, nothing found" — the closing criterion is checkable, so the agent can't quietly stop early.
- **Evidence chain, not vibes.** Every finding names the call path and reproduction conditions. No "possibly" / "seems like" — if it's uncertain, the agent reads the code and confirms.
- **Real acceptance commands.** Stage ① reads `package.json` / `pyproject.toml` / `Cargo.toml` / CI config to learn the project's *actual* typecheck / test / build commands. Those become the acceptance baseline — never invented.
- **A human gate in the middle.** The skill won't generate a fix order until you've ruled on the open decisions.
- **Any entry point.** Already have a report? Say "generate the goal prompt from this report" and it jumps straight to stage ③.

## Example

[**examples/**](examples/) walks the whole pipeline end-to-end across two models — Fable runs the audit, you rule on the decision gate, then Codex executes the generated goal prompt and fills in the progress table. The illustrative target is a small TypeScript CLI; every stage's real output file is included so you can see exactly what an audit run produces.

## Installation

**CLI (recommended)** — works with Claude Code, Codex, Cursor, and 70+ other agents:

```bash
npx skills add Haor/repo-audit
```

**Manual** — clone into your agent's skills directory:

```bash
git clone https://github.com/Haor/repo-audit ~/.claude/skills/repo-audit
```

## Usage

Once installed, the skill triggers automatically when you ask an agent to deeply audit or scan a repo for problems, or to turn an existing audit report into a fix goal prompt. You can also invoke it by name (`/repo-audit`).

Typical flow:

1. *"Deeply audit this repo and output a findings checklist."* → produces `AUDIT_REPORT_<date>.md`, then stops at the decision gate with a severity summary.
2. You rule on the open decisions.
3. The skill writes `FIX_GOAL_PROMPT.md` + an empty `FIX_PROGRESS.md`, then asks who should run it — this session, a delegated agent, or you take it elsewhere.

## License

MIT — see [LICENSE](LICENSE).
