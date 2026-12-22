---
name: fly-and-learn
description: >-
  Turn verified high-value AI-assisted work across any profession into a date-partitioned,
  indexable growth vault, daily/weekly digests, periodic reviews, role-targeted resumes,
  interview/defense drills, and vault linting. Use after verified milestones, key tradeoffs,
  quantified impact, deep root-cause guardrails, 0-to-1 workflows, or human corrections of AI;
  or when asked to log wins/lessons, digest past 24h/7d work, write reviews/resumes, run drills,
  or prune/deduplicate the vault. Don't use for routine project docs, code comments, or
  unverified brainstorms.
  触发：高价值产出/人类纠偏沉淀、每日/每周自动盘点、周报述职、简历提炼、面试答辩拷打、成长库巡检合并。
license: MIT
metadata:
  author: haiyoucuv
  version: "2.1.0"
---

# fly-and-learn

AI agents let you fly through delivery—this skill prevents your personal mastery, narrative clarity, and career evidence from being left behind, regardless of your profession or industry. Pure Markdown, zero runtime dependencies (works without Node.js or Python).

### Progressive Reference Loading (Load Only What Your Mode Needs)

| Mode | Load Before Acting |
| :--- | :--- |
| **Mode 1 · `Capture`** | [references/rubric.md](references/rubric.md) + [references/templates.md](references/templates.md) (Sections 1–3) |
| **Mode 2 · `Review`** / **Mode 3 · `Resume`** | User's `INDEX.md` first → matched `entries/` only (skip `rubric.md`) |
| **Mode 4 · `Drill`** | User's `INDEX.md` + [references/templates.md](references/templates.md) (Section 5) |
| **Mode 5 · `Lint`** | User's `INDEX.md` + [references/rubric.md](references/rubric.md) + [references/templates.md](references/templates.md) (Section 6) |

---

## 1. Vault Discovery (Zero Config Files · Convention Over Configuration)

Resolve the user's personal growth vault in order:

1. An explicit vault path specified by the user (in the current prompt or their own `AGENTS.md` / `CLAUDE.md`) or the environment variable `FLY_AND_LEARN_DIR` (if set and non-empty).
2. Default convention directory `~/.fly-and-learn/vault` (if it already exists, use it directly—zero setup required).
3. On first run (neither exists yet):
   - Ask the user once whether to initialize `~/.fly-and-learn/vault` or use another personal folder outside company repos (e.g., an Obsidian vault subfolder, which they can keep across sessions via `FLY_AND_LEARN_DIR`).
   - Initialize the vault structure below without writing any hidden behavior-modifying config files; never store personal career logs inside a tracked company repository unless gitignored.

### Date-Partitioned, Indexable Vault Layout

```text
<vaultDir>/
├── INDEX.md                                 # Master reverse-chronological index (ALWAYS scan this first!)
├── entries/
│   └── YYYY/
│       └── YYYY-MM/
│           └── YYYY-MM-DD-<slug>.md         # One atomic, YAML-frontmatter-indexed entry per milestone/lesson
├── weekly/
│   └── YYYY/
│       └── YYYY-Www.md                      # Weekly rollup linking to entries/YYYY/YYYY-MM/...
└── outputs/                                 # Derived secondary distillations (resumes, reviews, promotion docs)
    └── career-highlights.md                 # Optional rolling brag-doc / highlight bank
```

**Why this structure?**
- **Index-first retrieval**: Agents and humans scan `INDEX.md` (~1 line per entry) to filter by date, impact (`high` | `medium`), type, domain, project, or tags, then read *only* the matching atomic files—scaling cleanly to hundreds of entries without context bloat.
- **Date-partitioned & Obsidian/script-ready**: Every record lives in `entries/YYYY/YYYY-MM/YYYY-MM-DD-<slug>.md` with standardized YAML frontmatter (`date`, `title`, `type`, `impact`, `project`, `domain`, `pillars`, `tags`, `related`, `outcome`, `verified`).
- **Rich storage, crisp secondary distillation**: Keep full context, nuances, and evidence in atomic `entries/` (no artificial word crunch during capture); distill to tight target lengths later when generating resumes, memos, or review docs in `outputs/`.

> **Legacy Vault Compatibility**: If an existing vault has older monolithic files (e.g., `projects/*.md`, `pitfalls/root-cause-library.md`, `00-resume-highlights.md`) without `INDEX.md`, do not delete them silently—offer to migrate them into `entries/YYYY/YYYY-MM/` + `INDEX.md` or start indexing new records alongside them.

---

## 2. Five Operating Modes

### Mode 1 · `Capture` (In-Session Distillation & Daily/Weekly Batch Digest)
Trigger in two ways:
- **In-Session Capture**: right after a meaningful piece of work finishes **and is verified** (real execution, test/benchmark, user/business outcome, or stakeholder sign-off confirmed), when a **human correction of AI** uncovers a critical domain boundary/judgment, or when the user asks to record an insight or lesson.
- **Daily / Weekly Batch Digest (Backfill)**: when the user asks to digest/backfill their past 24 hours or past week (e.g., *"digest my high-value work from today/this week"*, or invoked from their agent's native scheduler such as `/automation` or `/schedule`). Inspect only user-approved local work signals (e.g., recent `git log` in the active workspace, recent daily notes/work logs the user points to, or summaries the user pastes), deduplicate against `INDEX.md`, filter strictly through the value gate, write only verified high-signal entries, and return a compact **1-screen Review Checklist** (logged items, skipped noise, and anything to trim) so the user only needs to review once a day or once a week.

1. **Apply the Universal Value Gate** ([references/rubric.md](references/rubric.md)):
   - Record ONLY if the work hits ≥1 of the 5 pillars: **Key Decisions & Tradeoffs**, **Quantified Impact & Optimization**, **Deep Root-Cause & Risk Guardrails**, **0-to-1 System / Asset / Workflow**, or **Transferable Methodology** (paying special attention to verified **human corrections of AI** that reveal tacit expertise).
   - **Never log noise or double-write sub-details**: skip routine busywork, textbook basics, and unverified guesses; do not split a sub-detail of an existing milestone into a duplicate standalone `lesson` unless it stands alone as a cross-project universal guardrail.
2. **Mandatory Privacy Sanitization** ([references/rubric.md](references/rubric.md)):
   - Strip all secrets/credentials, internal infrastructure/cloud-vendor identifiers, internal codenames, real client/customer names, PII, confidential financials/contracts, and large dumps of proprietary materials before writing.
3. **Write Atomic Entry & Update Index** ([references/templates.md](references/templates.md)):
   - Check `INDEX.md` first for deduplication: if extending an existing milestone from the same initiative, update that entry (or link via `related`) rather than creating redundant duplicates.
   - Write an atomic Markdown file with YAML frontmatter at `entries/YYYY/YYYY-MM/YYYY-MM-DD-<slug>.md` (`type`: `milestone` | `lesson` | `decision` | `framework`, `impact`: `high` | `medium`, optional `related: [...]`). Preserve rich context and verified evidence—avoid over-compressing details at capture time.
   - Every entry MUST include **The 30-Second Spoken Pitch** and **1–2 Likely Follow-Up Questions** so the user genuinely internalizes what was achieved with AI assistance.
   - Prepend 1 row to the top of `INDEX.md` (strict reverse-chronological order) with a relative link to the new entry.
   - Append a 1–2 line summary bullet (with relative link) to `weekly/YYYY/YYYY-Www.md`.
   - If `impact: high`, optionally append/refine an entry in `outputs/career-highlights.md`.
4. **Stay Non-Intrusive**:
   - When the user explicitly requests `Capture` or `Batch Digest`, write the sanitized entries directly and report exact file paths concisely (`[fly-and-learn] Logged "<title>" → entries/YYYY/YYYY-MM/YYYY-MM-DD-<slug>.md`).
   - When proactively proposing a capture at the end of an unrelated task, always ask briefly first before writing.

### Mode 2 · `Review` (Weekly / Monthly / Quarterly / Annual Synthesis)
Trigger when the user asks for a weekly report, monthly/quarterly summary, performance review, or promotion recap (周报 / 月报 / 季度总结 / 述职报告).
- Read `INDEX.md` first to filter entries within the target date window (prioritizing `impact: high` and tracing `related` chains for cohesive project arcs), then read the relevant `weekly/YYYY/*.md` and matched `entries/YYYY/YYYY-MM/*.md`.
- Synthesize into concise **Outcomes & Metrics / Key Decisions & Lessons / Risks & Next Steps** tailored for the intended audience (translating technical/domain jargon into business outcomes when writing for executives or non-specialist managers)—never dump raw task lists.
- Optionally save major periodic reports to `outputs/review-YYYY-<period>.md` if requested.

### Mode 3 · `Resume` (Role-Targeted Secondary Distillation)
Trigger when the user asks to draft or update resume bullets, promotion packets, portfolio case studies, or professional bios (简历亮点 / 晋升材料 / 项目案例).
- Ask (or infer) the target role, industry track, and output format (e.g., 1-page resume bullets, promotion narrative, case-study deck).
- Scan `INDEX.md` (prioritizing `impact: high` and following `related` chains) and `outputs/career-highlights.md` to select relevant entries by domain, project, or tags, then read only those matched atomic files.
- Perform **secondary distillation**: compress rich vault records into crisp, format-appropriate, quantified STAR bullets or narratives tailored to the target role—grounded strictly in verified records (never fabricate metrics).

### Mode 4 · `Drill` (Interview & Defense Simulation)
Trigger when the user asks to quiz them on recent AI-assisted work (模拟面试 / 述职答辩 / 反向拷打).
- Scan `INDEX.md` and pick 1–3 `impact: high` or high-complexity entries (decisions, tradeoffs, optimizations, or hard lessons).
- Act as a sharp domain-appropriate evaluator (staff interviewer, promotion committee member, or senior stakeholder): ask **one probing question at a time** (tradeoffs, failure modes, 10× scale, evidence rigor, why alternative B was rejected), wait for the user's reply, then give concrete feedback comparing their explanation against the real nuances in the entry.

### Mode 5 · `Lint` (Vault Hygiene, Deduplication & Pruning)
Trigger when the user asks to audit, clean up, deduplicate, merge, or prune their vault (巡检成长库 / 查重合并 / 删减低价值条目 / 检查断链).
- Scan `INDEX.md`, all files in `entries/`, and cross-links in `weekly/` and `outputs/`.
- Audit along 4 dimensions and present a concise, actionable report (see [references/templates.md](references/templates.md)):
  1. **Low-signal / Routine entries to remove**: textbook basics, routine hygiene, or entries lacking durable career/learning value.
  2. **Duplicates / Sub-details to merge**: overlapping entries (e.g., standalone `lesson` already covered by a parent `milestone`)—propose which details to fold into the primary entry before removing the duplicate.
  3. **Metadata & Causal Graph gaps**: missing `impact`, missing obvious `related` links between causally connected entries, or outdated entries superseded by newer work.
  4. **Structural & Sanitization health**: broken relative links, entries missing from `INDEX.md`, date-order violations, or subtle sanitization leaks (internal codenames, cloud-vendor prefixes).
- **Never delete silently**: wait for the user's confirmation (unless they explicitly asked to auto-apply), then execute merges/deletions, redirect affected links in `weekly/` and `outputs/`, and verify 0 broken links and 100% `INDEX.md` coverage.

---

## 3. Quality Guardrails

- **Verified facts & honest scope**: Never fabricate before/after metrics; when outcomes come from small-sample tests or noisy domains (AI, growth experiments, markets), note sample/scope honestly and pair headline numbers with deterministic structural evidence (steps removed, defects prevented, hours saved).
- **Index integrity**: Every file in `entries/` MUST have a corresponding row in `INDEX.md` with valid relative links and reverse-chronological ordering.
- **Language matching**: Write vault entries, index descriptions, and outputs in the user's preferred language (Chinese, English, etc.).
