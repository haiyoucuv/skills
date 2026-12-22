# Fly and Learn

**AI agents let you fly through work—don't let your growth be left behind.**

[中文文档](./README.zh-CN.md)

Today's strongest professionals—engineers, product managers, designers, marketers, analysts, operators, consultants, and researchers—deliver 10× faster with AI agents. The hidden cost? **Work moves so fast that you ship on Tuesday and forget why it worked by Friday.** When it's time for a weekly update, performance review, promotion defense, or job interview, you've created mountains of value—yet struggle to articulate the tradeoffs, root causes, and evidence as your own mastery.

**`fly-and-learn`** is a lightweight, zero-dependency, cross-agent **Agent Skill** built for **any profession** that turns high-speed AI-assisted sessions into a **date-partitioned, indexable, sanitized personal growth vault**:

- **Capture (Date-Partitioned & Noise-Free)**: Filters out routine busywork and records verified, high-signal outcomes (key decisions & tradeoffs, quantified impact, deep root-cause guardrails, 0-to-1 systems/workflows, transferable methodologies, and verified **human corrections of AI**) as atomic YAML-frontmatter files under `entries/YYYY/YYYY-MM/`—tagged with `impact` (`high` | `medium`) and `related` links, automatically indexed in `INDEX.md`, complete with a **30-second spoken pitch** and **likely follow-up questions**.
- **Review (Weekly / Quarterly / Annual Reports)**: Scans `INDEX.md` by date range and impact, follows `related` chains, and synthesizes verified wins, decisions, and risks into stakeholder-ready updates or performance reviews.
- **Resume (Secondary Distillation)**: Filters your vault via `INDEX.md` and distills rich raw entries into crisp, role-targeted STAR bullets, promotion narratives, or case studies—strictly grounded in verified facts.
- **Drill (Interview & Defense Simulation)**: Acts as a sharp interviewer, promotion panelist, or senior stakeholder quizzing you on the hardest decisions *your AI agent just helped you deliver*, turning fast delegation into genuine personal mastery.
- **Lint (Periodic Deduplication & Pruning)**: Audits `INDEX.md` and all entries to flag low-signal trivia, overlapping duplicates to merge, missing `related` links, broken links, and subtle sanitization leaks—keeping your vault razor-sharp over months and years.

---

## Works Across Major AI Agents & Professions

Pure standard `SKILL.md` format—zero vendor lock-in, zero runtime dependencies:

- **Agents**: **Antigravity** · **Claude Code** · **Cursor** · **Codex CLI** · **Gemini CLI** · **Pi / OpenCode / Windsurf**
- **Professions**: Software & AI Engineering · Product Management · Design · Growth & Marketing · Operations · Data & Analytics · Finance & Legal · Consulting & Research · Content Creation

---

## Installation

### Option 1: Via Skills CLI (Recommended)

```bash
npx skills add haiyoucuv/skills --skill fly-and-learn
```

### Option 2: Manual Global Install (Zero Node.js / Python Required)

Ideal for non-technical professionals (product, finance, operations, legal, consulting) or machines without Node.js—download and copy `skills/fly-and-learn` directly into your agent's global skills directory:

- **Cross-agent standard**: `~/.agents/skills/fly-and-learn/`
- **Antigravity**: `~/.gemini/config/skills/fly-and-learn/`
- **Claude Code**: `~/.claude/skills/fly-and-learn/`

---

## Date-Partitioned Indexable Vault & Privacy First

`fly-and-learn` uses **convention over configuration**—zero hidden config files and zero pollution of your company repository:

1. Checks `FLY_AND_LEARN_DIR` environment variable (or an explicit path you state in your prompt / `AGENTS.md`), otherwise defaults cleanly to `~/.fly-and-learn/vault`.
2. On first run, confirms whether to initialize `~/.fly-and-learn/vault` or use your **Obsidian Vault** / custom private folder.
3. Enforces a **strict universal sanitization rubric** (`references/rubric.md`): strips secrets, internal URLs/codenames, cloud-vendor bucket prefixes, client names, PII, and confidential business data before writing a single line.

```text
<your-vault>/
├── INDEX.md                                 # Master index table (agents scan this first!)
├── entries/
│   └── YYYY/
│       └── YYYY-MM/
│           └── YYYY-MM-DD-<slug>.md         # Atomic YAML-frontmatter entry (milestone / decision / lesson / framework)
├── weekly/
│   └── YYYY/
│       └── YYYY-Www.md                      # Weekly rollup linking to entries/
└── outputs/
    └── career-highlights.md                 # Rolling brag-doc & derived resume/review drafts
```

Because every entry is stored as an atomic, date-partitioned file with YAML frontmatter and indexed in `INDEX.md`:
- **Agents don't burn context** reading giant monolithic logs—they scan `INDEX.md` first and open only the matching entries.
- **Capture stays rich**—no artificial word-count crunch while logging; tight compression happens later during secondary distillation (resumes, memos, reviews).
- **Works natively with Obsidian** (including Dataview queries on YAML frontmatter), Git, and `grep`/`rg`.

### What Your Vault Looks Like (Cross-Industry Preview)

`INDEX.md`:

```markdown
| Date | Impact | Type | Project / Topic | Title | Tags | Headline Outcome | File |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-22 | `high` | `milestone` | `monthly-close` | Automated Multi-Entity Reconciliation Workflow | `finance`, `automation`, `audit` | Close cycle `5d -> 1.5d (-70%)`, `0` audit exceptions | [2026-12-22-close-automation.md](./entries/2026/2026-12/2026-12-22-close-automation.md) |
| 2026-12-21 | `high` | `decision` | `growth-onboarding` | Self-Serve Onboarding Funnel Redesign | `product`, `growth`, `analytics` | Day-7 activation `+18%`, support tickets `-40%` | [2026-12-21-onboarding-redesign.md](./entries/2026/2026-12/2026-12-21-onboarding-redesign.md) |
| 2026-12-20 | `high` | `lesson` | `web-security` | Cloud Storage Wildcard CSP Bypass Guardrail | `security`, `csp`, `guardrail` | Blocked multi-tenant bypass; `0` false positives | [2026-12-20-storage-csp-guardrail.md](./entries/2026/2026-12/2026-12-20-storage-csp-guardrail.md) |
```

---

## Optional: 100% Automatic Trigger Across Every Session

Because Agent Skills load progressively on demand, `fly-and-learn` works out of the box whenever you mention logging, retrospectives, weekly reports, reviews, resumes, or interview/defense prep.

If you want your agent to **automatically evaluate high-value milestones at the end of every session without being noisy**, paste these restrained lines into your always-on global rules — **Antigravity** (`~/.gemini/config/rules/fly-and-learn.md`), **Claude Code** (`~/.claude/CLAUDE.md`), **Codex** (`~/.codex/AGENTS.md`), or **Cursor** (`.cursorrules`):

```markdown
## Fly and Learn (High-Bar Personal Growth Capture)
- Only after completing and verifying a genuinely high-value milestone (non-trivial tradeoff, significant quantified win, deep root-cause guardrail, 0-to-1 workflow/system, or a verified user correction of AI), append at most one short trailing line asking whether to log it via the `fly-and-learn` skill—never write silently without asking.
- Stay completely silent on routine work, Q&A, small fixes, docs/formatting edits, or unverified ideas.
```

---

## Quick Usage Prompts

- *"Log what we just completed with `fly-and-learn`."*
- *"Use `fly-and-learn` to digest my verified high-value work from today / this week into my vault and show me a short review checklist."*
- *"Generate my weekly / quarterly review from my `fly-and-learn` vault."*
- *"Distill 4 crisp STAR resume bullets targeting Senior Product / AI Agent / Growth Lead roles from my vault."*
- *"Quiz me like a tough interviewer / promotion panel on the 3 hardest decisions I made this month."*
- *"Lint and prune my `fly-and-learn` vault—flag low-value entries, overlapping duplicates to merge, and any broken links."*

---

## License

[MIT](../../LICENSE)
