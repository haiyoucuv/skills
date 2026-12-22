# Universal Value Gate & Privacy Sanitization Rubric

## 1. High-Value Gate (At Least 1 Pillar + Verified Outcome)

`fly-and-learn` works across **all professions** (engineering, product, design, growth/marketing, operations, data, finance, legal, consulting, research, content/creative). Only capture work that passes **both**:
- **(A) Verified in reality**: real execution, test/benchmark, live rollout, measurable business/user result, or stakeholder sign-off; AND
- **(B) Matches at least 1 pillar below**:

| Pillar (`pillars` tag) | What Counts | Cross-Industry Examples |
| :--- | :--- | :--- |
| **1. Key Decisions & Tradeoffs** (`tradeoff`) | Non-trivial choice where alternatives were compared and rejected under real constraints (cost, risk, speed, quality, UX, compliance) | Progressive-disclosure docs vs. Turn-1 MCP schema bloat; cutting scope to hit launch window; choosing subscription vs. usage-based pricing; vendor/compliance risk tradeoff |
| **2. Quantified Impact & Optimization** (`metrics`) | Measurable win in speed, cost, conversion, revenue, quality, throughput, accuracy, or error rate | Pipeline time `32m -> 21m (-34%)`; onboarding conversion `+18%`; ad CPA `-27%`; monthly close cut from `5d -> 1.5d`; support ticket deflection `+40%` |
| **3. Deep Root-Cause & Risk Guardrails** (`guardrail`) | Non-obvious failure, crisis, compliance/security trap, or bottleneck where true root cause was proven and a permanent guardrail/SOP was established | Strict CSP breaking WebGL shaders; attribution double-counting in campaign analytics; contract clause liability loophole; supplier bottleneck solved with dual-sourcing SOP |
| **4. 0-to-1 System / Asset / Workflow** (`system`) | Building a reusable tool, automation, playbook, template, evaluation framework, product module, or closed-loop process from scratch | Automated smoke-test & self-fix loop; reusable user-research rubric; cross-team crisis playbook; automated financial reconciliation pipeline; multi-channel content SOP |
| **5. Transferable Methodology** (`methodology`) | Generalizable mental model, diagnostic approach, or AI-collaboration pattern valuable across companies, roles, and industries | Control-group ablation to diagnose LLM mode collapse; structured executive memo framing; hypothesis-driven A/B testing rubric; negotiation BATNA playbook |

### High-Priority Capture Signal: Human Correction of AI
Whenever the user **interrupts, rejects, or corrects** a plausible-looking AI proposal based on real-world domain judgment, risk intuition, stakeholder reality, or hard-won experience—and that correction is verified—treat it as a **top-priority capture signal** (typically under `tradeoff`, `guardrail`, or `methodology`). Moments where humans override AI expose the highest-value tacit expertise that generic models lack.

### Hard Noise Blacklist (NEVER Capture)
- Routine daily busywork: standard CRUD, copy/typo fixes, formatting/lint cleanups, routine meeting notes without decisions, mechanical form-filling or ticket shuffling.
- Routine administrative actions: standard commits/merges, routine status emails, file moves, routine repo housekeeping without non-trivial tradeoffs, mechanical dependency or template bumps.
- Basic textbook or documentation trivia (e.g., standard CSS/API behavior easily looked up in 10 seconds) that lowers the vault's signal density.
- Duplicate sub-details: do NOT spin off a sub-detail of an existing `milestone` into a separate standalone `lesson` unless it truly stands alone as a cross-project universal guardrail.
- Unverified theories, brainstorms, abandoned drafts, or "TODO: maybe try later" ideas with no verified result.

### Impact Rating (`impact: high | medium`)
- **`high`**: Flagship milestone, major quantified win, critical architectural/strategic tradeoff, or universal cross-project risk guardrail—prime material for resumes, promotion packets, and high-stakes interviews.
- **`medium`**: Solid supporting win, reusable helper/pattern, or practical cross-project debugging/operations pitfall worth keeping for fast future recall, even if rarely placed on a 1-page resume.

---

## 2. Evidence & Rigor Guidelines

- **Keep capture rich, distill later**: Atomic entries in `entries/YYYY/YYYY-MM/` do not need to be artificially short—preserve the context, rejected alternatives, and nuances needed to defend the work months later. Tight word budgets apply only during **secondary distillation** (e.g., Mode 3 `Resume` bullets).
- **Guard against noisy metrics**: For small-sample benchmarks or stochastic domains (LLM outputs, marketing tests, user surveys), always record the **baseline & sample scope** (e.g., `N=4`, same model/segment, time window) AND pair headline percentages with **deterministic structural evidence** (e.g., manual steps removed, tool/vendor calls cut `14 -> 2`, error classes eliminated) so claims hold up under tough questioning.
- **Capture business & collaborative impact when available**: Beyond execution metrics, note downstream business impact (cost, revenue, retention, adoption) and cross-team alignment when applicable.

---

## 3. Mandatory Privacy & Sanitization Checklist

Before writing **any** line to the personal growth vault, verify every item:

- [ ] **Zero Secrets & Credentials**: No API keys, Bearer tokens, passwords, cookies, signing keys, `.env` values, or private authentication links.
- [ ] **Zero Internal Infra & Org Identifiers**: Strip internal IPs, intranet URLs, private storage bucket names, cloud-vendor-specific bucket prefixes (e.g., `tos-cn-`, `oss-cn-`), internal service endpoints, and opaque internal project/tier codenames—replace with clear generic labels (e.g., `<internal-api>`, `<object-storage>`, `Standard Tier / Pro Tier`).
- [ ] **Zero Confidential Business & Personal Data**: No real client/customer/partner names, employee or user PII, undisclosed revenue/margin/pricing figures, or confidential legal/contract terms. Use relative improvements (`-34%`, `2.5×`) or anonymized ranges when absolute numbers are sensitive.
- [ ] **Zero Proprietary Dumps**: Summarize frameworks, mechanisms, decisions, and patterns in your own words—never paste large blocks of company source code, confidential system prompts, client decks, contracts, or raw internal datasets.
- [ ] **Workspace Isolation**: Never write personal vault files inside a tracked company repository unless explicitly placed inside a gitignored directory.
