# Vault File Templates (Date-Partitioned & Indexable)

Match the user's preferred language (English, Chinese, etc.) when filling these templates. Keep atomic entries rich and self-contained; save aggressive length compression for secondary distillation (e.g., Mode 3 `Resume`).

---

## 1. Master Index (`INDEX.md`)

Always keep newest entries at the **top** (strict reverse-chronological order). Agents MUST scan this file first before reading individual entries.

```markdown
# Growth Vault Index

> Master catalog of verified milestones, decisions, frameworks, and lessons. Scan this table first to filter by date, type, project, domain, or tag, then open only the matching entry file.

| Date | Impact | Type | Project / Topic | Title | Tags | Headline Outcome | File |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-22 | `high` | `milestone` | `growth-onboarding` | Funnel Attribution & Self-Serve Onboarding Redesign | `growth`, `analytics`, `ux` | Activation `+18%`, manual support tickets `-40%` | [2026-12-22-onboarding-redesign.md](./entries/2026/2026-12/2026-12-22-onboarding-redesign.md) |
| 2026-12-21 | `high` | `lesson` | `web-security` | Cloud Storage Wildcard CSP Bypass & Strict Bucket Allowlist | `security`, `csp`, `guardrail` | Eliminated multi-tenant bypass risk; `0` false positives | [2026-12-21-storage-wildcard-csp.md](./entries/2026/2026-12/2026-12-21-storage-wildcard-csp.md) |
```

**`Type` vocabulary**:
- `milestone` — End-to-end delivery, optimization, or 0-to-1 system/asset
- `decision` — Major strategic, product, architecture, or operational tradeoff
- `lesson` — Deep root-cause postmortem, pitfall, or risk guardrail
- `framework` — Transferable methodology, playbook, or reusable workflow

---

## 2. Atomic Date-Partitioned Entry (`entries/YYYY/YYYY-MM/YYYY-MM-DD-<slug>.md`)

Use lowercase kebab-case for `<slug>` (concise, ASCII-friendly, e.g., `2026-12-22-onboarding-redesign.md`). Include YAML frontmatter on every entry for instant indexing via Agents, Obsidian Dataview, or search tools.

### Variant A: `milestone` / `decision` / `framework`

```markdown
---
date: YYYY-MM-DD
title: "<Concise, Self-Explanatory Title>"
type: milestone          # milestone | decision | framework
impact: high             # high | medium
project: "<project-or-initiative-slug>"
domain: "<e.g., AI Agent / Product Growth / Operations / Finance / Engineering / Design>"
pillars: [tradeoff, metrics]   # subset of: tradeoff, metrics, guardrail, system, methodology
tags: [tag-1, tag-2, tag-3]
related: []              # optional: related entry slugs (e.g., [2026-12-21-storage-wildcard-csp])
outcome: "<One-line verified outcome or key takeaway>"
verified: true
---

# YYYY-MM-DD · <Concise Title>

## Context & Bottleneck
What problem, constraint, or opportunity triggered this work? Include baseline evidence or business/user context.

## Approach & Key Tradeoffs (Why)
What was designed, built, or decided—AND why alternative approaches were rejected.

## Verified Result & Evidence
Hard numbers, sample/baseline scope, deterministic structural evidence (steps/calls/defects removed), or verified stakeholder/business outcomes.

## Permanent Guardrail / Reusable Asset *(optional)*
Any SOP, playbook, template, automated check, or reusable framework left behind so the win compounds.

## 30-Second Spoken Pitch
2–4 natural sentences explaining this achievement clearly in an interview, performance review, or executive update without reading notes.

## Likely Follow-Up Questions
- **Q1**: <Tough question on tradeoff, failure mode, data rigor, or scaling>
  - *Key points*: <Crisp bullet points to answer solidly>
- **Q2** *(optional)*: <Second probing angle>
  - *Key points*: <Crisp bullet points>
```

### Variant B: `lesson` (Deep Root-Cause / Pitfall / Risk Guardrail)

```markdown
---
date: YYYY-MM-DD
title: "<Symptom, Failure Mode, or Risk Signature>"
type: lesson
impact: high             # high (universal critical guardrail) | medium (practical recall pitfall)
project: "<project-or-initiative-slug>"
domain: "<e.g., Web Security / Campaign Analytics / Compliance / Supply Chain / LLM Runtime>"
pillars: [guardrail]
tags: [tag-1, tag-2, tag-3]
related: []              # optional: related entry slugs
outcome: "<One-line permanent guardrail or takeaway>"
verified: true
---

# YYYY-MM-DD · <Symptom or Risk Signature>

## Symptom / Incident
Exact observable failure, bottleneck, or risk exposure.

## Root Cause
True underlying mechanism (not the superficial guess).

## Fix & Permanent Guardrail
How it was resolved AND what process, check, SOP, or constraint prevents recurrence automatically.

## Transferable Takeaway
One-sentence principle to carry to future projects or roles.

## 30-Second Spoken Pitch
2–3 natural sentences summarizing the incident, root cause, and systemic fix.

## Likely Follow-Up Questions
- **Q**: <Probing question on edge cases or how to verify the guardrail stays effective>
  - *Key points*: <Crisp answer points>
```

---

## 3. Weekly Rollup (`weekly/YYYY/YYYY-Www.md`)

Link every item back to its atomic file in `entries/YYYY/YYYY-MM/` so details stay one click away without duplicating paragraphs.

```markdown
# Weekly Growth & Delivery · YYYY-Www

## Key Outcomes
- **[Project / Topic]** <Outcome + verified metric> ([details](../../entries/YYYY/YYYY-MM/YYYY-MM-DD-<slug>.md))

## Key Decisions & Hard Problems Solved
- <Decision/tradeoff or root-cause fix> ([details](../../entries/YYYY/YYYY-MM/YYYY-MM-DD-<slug>.md))

## Reusable Learnings
- <Transferable mental model, workflow, or guardrail>

## Risks & Next Steps
- <Open risk, dependency, or next week's top priority>
```

---

## 4. Derived Outputs (`outputs/career-highlights.md`)

This is a **rolling highlight bank** (brag doc). Feel free to keep enough nuance here so context isn't lost; when Mode 3 (`Resume`) generates a target resume or promotion summary, it performs **secondary distillation** tailored to the target role and length limit (e.g., crisp 1–2 line STAR bullets for a 1-page resume).

```markdown
# Career Highlights & Narrative Bank

## Track: <e.g., AI Agent Engineering / Product Strategy & Growth / Operations Leadership>
- **<Headline Capability>**: <Context & scale> + <Core solution & tradeoff> + **<Verified outcome>** *(sources: [entry-1](../entries/YYYY/YYYY-MM/YYYY-MM-DD-slug.md))*.
```

---

## 5. Interview & Defense Drill Format (Mode 4 · Interactive)

When running **Mode 4 · Drill**:
1. Pick 1–3 high-complexity entries from `INDEX.md` and briefly announce the selected topic (1 line).
2. Ask **1 focused, high-bar question at a time** (adapted to the user's domain—e.g., architecture/security tradeoff, metric causality & sample bias, stakeholder conflict, risk boundary, or 10× scale).
3. Wait for the user's reply.
4. Give direct, constructive feedback on **Clarity / Depth / Tradeoff & Evidence Rigor**, highlight any missed nuance from the real vault record, and offer a sharper 30-second phrasing before moving to the next question.

---

## 6. Vault Lint & Prune Report Format (Mode 5 · Hygiene)

When running **Mode 5 · Lint**, present recommendations grouped by clear action buckets before deleting or merging anything:

```markdown
### Vault Lint & Prune Report

#### 1. Recommend Remove (Low-Signal / Basic Trivia)
| Entry | Reason |
| :--- | :--- |
| `YYYY-MM-DD-slug.md` | <Why it dilutes vault signal density> |

#### 2. Recommend Merge & Remove Duplicate
| Duplicate Entry | Merge Into | Details to Preserve Before Removal |
| :--- | :--- | :--- |
| `YYYY-MM-DD-sub.md` | `YYYY-MM-DD-main.md` | <Any unique nuance/metric to fold into main entry> |

#### 3. Metadata / Graph / Health Fixes
- Missing `related` links: `entry-a` ↔ `entry-b`
- Broken links / missing `INDEX.md` rows / sanitization leaks: <list or "None">
```

Wait for user approval (unless explicitly told to auto-apply), then apply changes, redirect affected links in `weekly/` and `outputs/`, and confirm `0` broken links and `100%` `INDEX.md` coverage.
