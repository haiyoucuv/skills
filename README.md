<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/brand-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/brand-light.png" />
  <img alt="haiyoucuv" src="./assets/brand-light.png" width="220" />
</picture>

# haiyoucuv/skills

**Curated, zero-dependency Agent Skills (`SKILL.md` standard) for high-leverage work.**

Compatible with **Antigravity, Claude Code, Cursor, Codex CLI, Gemini CLI, Pi, Windsurf**, and 50+ AI agents.

**English** · [简体中文](./README.zh-CN.md)

[![GitHub Stars](https://img.shields.io/github/stars/haiyoucuv/skills?style=flat-square&logo=github&color=4f46e5)](https://github.com/haiyoucuv/skills/stargazers)
[![skills.sh](https://img.shields.io/badge/skills.sh-Install%20via%20CLI-06b6d4?style=flat-square)](https://skills.sh/haiyoucuv/skills/fly-and-learn)
[![Agent Skills Standard](https://img.shields.io/badge/standard-agentskills.io-6366f1?style=flat-square)](https://agentskills.io)
[![Zero Dependencies](https://img.shields.io/badge/runtime-Pure%20Markdown%20(Zero%20Deps)-10b981?style=flat-square)](./skills/fly-and-learn/SKILL.md)
[![License: MIT](https://img.shields.io/github/license/haiyoucuv/skills?style=flat-square)](./LICENSE)

</div>

---

## Quick Install via [`skills.sh`](https://skills.sh/haiyoucuv/skills/fly-and-learn)

```bash
# Install a single skill (recommended)
npx skills add haiyoucuv/skills --skill fly-and-learn

# Or install all skills in this repository
npx skills add haiyoucuv/skills
```

> **No Node.js or Python installed?** Ideal for non-technical professionals (product, finance, operations, legal, consulting). Every skill in this repo is **100% pure Markdown** — download the folder under `skills/<skill-name>/` and drop it directly into your agent's global skills directory (`~/.agents/skills/`).

---

## Featured Skill: `fly-and-learn`

> **You ship 10× faster with AI agents — then forget why it worked by Friday.**
> When weekly reports, performance reviews, promotion defenses, or interviews arrive, you've delivered mountains of value yet struggle to recall the tradeoffs, root causes, and numbers as your own mastery.

<div align="center">
  <img src="./assets/preview.png" width="100%" alt="fly-and-learn preview: date-partitioned INDEX.md vault and Mode 4 Mock Interview Drill" />
</div>

### Five Built-in Modes (Zero Setup, All Professions)

1. **`Capture` (In-Session & Daily/Weekly Batch Digest)** — Filters out routine busywork and captures only verified high-signal work (key tradeoffs, quantified wins, root-cause guardrails, 0-to-1 workflows, transferable methodologies, and verified **human corrections of AI**) — either right after a task or via a hands-free **daily/weekly backfill digest** — into date-partitioned YAML Markdown files under `entries/YYYY/YYYY-MM/`, automatically indexed in `INDEX.md` with a **30-second spoken pitch** and **tough follow-up questions**.
2. **`Review` (Weekly / Quarterly / Annual Reports)** — Scans `INDEX.md` by date and `impact`, follows `related` causal chains, and turns raw entries into manager-ready updates (translating domain jargon into business impact).
3. **`Resume` (Role-Targeted Secondary Distillation)** — Keep full nuance at capture time; distill on demand into crisp, quantified STAR resume bullets or promotion narratives strictly grounded in verified records.
4. **`Drill` (Interview & Promotion Defense Simulation)** — Acts as a tough interviewer or promotion panelist quizzing you one probing question at a time on the hardest decisions *your AI agent just helped you deliver*.
5. **`Lint` (Vault Hygiene, Deduplication & Pruning)** — Audits `INDEX.md` and all entries to flag low-signal trivia, overlapping duplicates to merge, missing `related` links, broken links, and sanitization leaks.

---

## Why `fly-and-learn` vs. Alternatives?

| Capability | **`fly-and-learn`** | Manual Notes (Notion / Obsidian) | AI Memory Plugins (`claude-mem` / `basic-memory`) | Git Brag Tools (`bragdoc`) |
| :--- | :---: | :---: | :---: | :---: |
| **Works for Any Profession** (Eng, Product, Finance, Ops, Legal…) | **Yes** | Yes | Mostly devs | Devs / Git only |
| **Designed for Human Mastery** (30s Pitch + Interview/Defense Drill) | **Yes** | Manual | No (for AI context) | No |
| **Zero Runtime Dependencies** (No Node.js / Python / DB / MCP needed) | **Yes (Pure `.md`)** | SaaS / App | Requires MCP / DB | Requires CLI / Git |
| **Index-First Date-Partitioned Vault** (`INDEX.md` + YAML + `related`) | **Yes** | Manual | Vector / Graph | Flat / App DB |
| **Mandatory Privacy Sanitization & Repo Isolation** | **Built-in** | Manual | Varies | Local Git |
| **Built-in Deduplication & Pruning (`Lint` Mode)** | **Yes** | Manual | Rare | No |

---

## Available Skills

| Skill | Summary | Docs | Install |
| :--- | :--- | :---: | :--- |
| **`fly-and-learn`** | Date-partitioned, indexable personal growth vault, periodic reviews, secondary STAR resume distillation, mock interview/defense drills, and vault linting across any profession. | [EN](./skills/fly-and-learn/README.md) · [中文](./skills/fly-and-learn/README.zh-CN.md) | `npx skills add haiyoucuv/skills --skill fly-and-learn` |

---

## Vault Layout (Obsidian & Git Ready)

```text
<your-vault>/
├── INDEX.md                                 # Master reverse-chronological index (agents scan this first!)
├── entries/
│   └── YYYY/
│       └── YYYY-MM/
│           └── YYYY-MM-DD-<slug>.md         # Atomic YAML-frontmatter entry (impact, type, related, 30s pitch)
├── weekly/
│   └── YYYY/
│       └── YYYY-Www.md                      # Weekly rollup linking directly to entries/
└── outputs/
    └── career-highlights.md                 # Rolling brag-doc & derived resume/review drafts
```

### Hands-Free Daily / Weekly Review Workflow (Set & Forget)

Prefer **zero interruptions while working** and only want to review once a day or once a week? Pair `fly-and-learn`'s built-in **Batch Digest** with your agent's native scheduler (or a single Friday prompt):

- **Antigravity (`/automation`) / Claude Code (`/schedule` or `/loop`) / OS Cron**: schedule daily at 20:00 or every Friday at 17:30 with:
  > *"Use `fly-and-learn` to digest my verified high-value work from the past 24 hours (or 7 days), log sanitized entries to my vault, update `INDEX.md` and weekly rollup, and show me a 1-screen review checklist."*
- **Zero-scheduler habit**: simply paste that same sentence every Friday afternoon—then spend 30 seconds skimming `INDEX.md`.

### Optional: Auto-Evaluate Milestones Every Session

Paste these 3 restrained lines into your always-on global rules — **Antigravity** (`~/.gemini/config/rules/fly-and-learn.md`), **Claude Code** (`~/.claude/CLAUDE.md`), **Codex** (`~/.codex/AGENTS.md`), or **Cursor** (User Rules / `.cursorrules`):

```markdown
## Fly and Learn (High-Bar Personal Growth Capture)
- Only after completing and verifying a genuinely high-value milestone (non-trivial tradeoff, significant quantified win, deep root-cause guardrail, 0-to-1 workflow/system, or a verified user correction of AI), append at most one short trailing line asking whether to log it via the `fly-and-learn` skill—never write silently without asking.
- Stay completely silent on routine work, Q&A, small fixes, docs/formatting edits, or unverified ideas.
```

---

## Star & Contributing

If `fly-and-learn` helps you turn fast AI delivery into lasting career assets, consider giving this repo a **Star** so more builders and professionals can discover it on GitHub and [`skills.sh`](https://skills.sh/haiyoucuv/skills/fly-and-learn).

PRs, feedback, and cross-industry rubric improvements are always welcome!

## License

[MIT](./LICENSE)
