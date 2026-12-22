# Fly and Learn（飞速交付，不忘沉淀）

**用 AI Agent 工作像在飞，别让自己的成长被甩在身后。**

[English README](./README.md)

现在擅长用 AI Agent 的职场人——无论是研发、产品、运营、增长、设计、数据分析，还是金融、法务、咨询、研究与内容创作——交付速度早就不像开车，而像在飞。但飞得太快也有一个普遍痛点：**今天让 Agent 帮你啃下了一个极难的决策、优化或复盘，明天切到下一个任务就忘得一干二净；做了海量实事，写周报、年终述职、晋升答辩或出去面试时却讲不清楚细节、权衡和证据。**

**`fly-and-learn`** 是一个**零依赖、跨平台、全行业通用**的开源 Agent Skill，帮你把高速 AI 协作中真正有价值的产出，自动沉淀成**按日期分目录、带总索引、可直接检索**的个人成长资产库：

- **去噪沉淀（Capture）**：内置全行业通用的价值门禁，**拒绝日常琐事与流水账**，只记录经验证的 5 类高价值产出（关键决策与权衡、量化提效与增长、深度复盘与永久防线、0→1 体系/工具/工作流、可迁移方法论），并重点捕捉**「人类纠偏 AI」时暴露的稀缺领域判断力**；按 `entries/YYYY/YYYY-MM/YYYY-MM-DD-<slug>.md` 独立建档并自动写入 YAML 元数据（含 `impact` 影响力评级与 `related` 因果关联）和 `INDEX.md` 总索引，每条附带**「30 秒口述版」**和**「高频追问」**。
- **周期复盘（Review）**：先查 `INDEX.md` 按日期与 `impact` 筛选、沿 `related` 串联项目主线，一键生成面向管理者或述职场景的周报、月报、季度/年度复盘。
- **二次提炼简历与述职（Resume）**：原始记录允许保留充足上下文与细节；需要写简历、晋升材料或项目案例时，按目标岗位和篇幅要求做**二次精炼**，严格基于已验证事实，绝不编造数据。
- **面试与答辩反向拷打（Drill）**：从索引中挑出你最近靠 AI 完成的 1~3 个最难决策或项目，扮演面试官、晋升评委或高管连续追问，把 Agent 干的活真正内化成你的个人实力。
- **定期瘦身与巡检（Lint）**：扫描 `INDEX.md` 与全库文档，自动找出低价值基础常识、可合并的重复条目、缺失的因果关联、断链与细微脱敏漏网，给出可审核的删减合并清单，防止成长库越积越水。

---

## 全平台 AI Agent & 全行业通用

纯标准 `SKILL.md` 结构，无任何私有平台绑定，零运行时依赖：

- **支持工具**：**Antigravity** / **Claude Code** / **Cursor** / **Codex CLI** / **Gemini CLI** / **Pi** / **Windsurf**
- **适用人群**：软件与 AI 工程 · 产品经理 · 设计 · 运营与增长 · 市场营销 · 数据分析 · 金融与法务 · 咨询与学术研究 · 内容创作

---

## 安装方式

### 方式一：通过 Skills CLI 一键安装（推荐）

```bash
npx skills add haiyoucuv/skills --skill fly-and-learn
```

### 方式二：手动放入全局 Skills 目录（无需安装 Node.js / Python）

适合财务、产品、运营、法务、咨询等非研发职场人，或电脑未安装 Node.js 的环境——直接下载并把 `skills/fly-and-learn` 文件夹复制到对应工具的全局目录即可，全程纯 Markdown 零依赖运行：

- **跨 Agent 通用目录**：`~/.agents/skills/fly-and-learn/`
- **Antigravity**：`~/.gemini/config/skills/fly-and-learn/`
- **Claude Code**：`~/.claude/skills/fly-and-learn/`

---

## 按日期分档、可索引文档结构 & 强制脱敏红线

- **零配置文件（约定优于配置）**：优先读取环境变量 `FLY_AND_LEARN_DIR`（或你在对话/`AGENTS.md` 中声明的目录），未设置时默认使用 `~/.fly-and-learn/vault`（也可自由指向 **Obsidian 知识库** 或个人私密文件夹），不写隐藏行为配置文件，绝不污染公司业务仓库。
- **索引先行，百篇不爆上下文**：所有记录按年/月日期分独立文档存储，并附标准 YAML Frontmatter（日期、类型、项目、领域、标签、核心结果）；AI 或人检索时先扫一遍轻量 `INDEX.md`，再按需打开命中的那几篇，避免单文件越滚越大。
- **原档保留细节，用时二次压缩**：沉淀阶段不强压字数，完整保留背景、权衡与证据；输出简历或汇报时再按目标场景二次提炼。
- **全行业强制脱敏**：内置脱敏清单（`references/rubric.md`），落盘前自动剥离凭据密钥、内网域名/云厂商特征前缀、内部项目代号、客户/合作方真名、个人隐私（PII）、未公开商业数据与大段内部资料原文。

```text
<你的个人成长库>/
├── INDEX.md                                 # 总索引表（按日期倒序，检索必先读此文件）
├── entries/
│   └── YYYY/
│       └── YYYY-MM/
│           └── YYYY-MM-DD-<slug>.md         # 按日期拆分的原子文档（含 YAML 索引元数据）
├── weekly/
│   └── YYYY/
│       └── YYYY-Www.md                      # 按周汇总（相对链接指向对应 entries/）
└── outputs/
    └── career-highlights.md                 # 滚动亮点素材库 & 二次提炼的简历/述职草稿
```

### 真实效果预览（全行业示例）

`INDEX.md` 索引表示例：

```markdown
| Date | Impact | Type | Project / Topic | Title | Tags | Headline Outcome | File |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-22 | `high` | `milestone` | `monthly-close` | 多主体月结自动对账工作流搭建 | `finance`, `automation`, `audit` | 月结周期 `5天→1.5天（-70%）`，审计异常 `0` | [2026-12-22-close-automation.md](./entries/2026/2026-12/2026-12-22-close-automation.md) |
| 2026-12-21 | `high` | `decision` | `growth-onboarding` | 新手引导漏斗归因与自助化改版 | `product`, `growth`, `analytics` | 7 日激活 `+18%`，人工工单 `-40%` | [2026-12-21-onboarding-redesign.md](./entries/2026/2026-12/2026-12-21-onboarding-redesign.md) |
| 2026-12-20 | `high` | `lesson` | `web-security` | 公有云对象存储通配符 CSP 绕过防线 | `security`, `csp`, `guardrail` | 封死同区建桶绕过风险，单测 `0` 误报 | [2026-12-20-storage-csp-guardrail.md](./entries/2026/2026-12/2026-12-20-storage-csp-guardrail.md) |
```

---

## 可选：开启全会话 100% 自动触发

标准 Skill 属于按需加载；如果你希望 Agent 每次完成重大产出后**自动评估提醒、又不会在日常杂事上频繁打扰**，只需把下面克制版规则贴进对应工具的全局常驻规则——**Antigravity**（`~/.gemini/config/rules/fly-and-learn.md`）、**Claude Code**（`~/.claude/CLAUDE.md`）、**Codex**（`~/.codex/AGENTS.md`）或 **Cursor**（`.cursorrules`）：

```markdown
## Fly and Learn（高门槛个人成长沉淀）
- 仅在完成并验证通过真正高价值的产出（关键决策与权衡、明显量化提效、深坑根因防线、0-to-1 体系/工作流，或人类明显纠偏 AI 的瞬间）时，在回复末尾用最多一行简短询问是否调用 `fly-and-learn` 记录，不擅自静默落盘。
- 日常开发、普通问答、小修小补、改文档或未验证猜想一律保持静默（宁漏勿滥）。
```

---

## 常用触发口令

- 「用 `fly-and-learn` 把刚才这次决策/优化沉淀下来」
- 「用 `fly-and-learn` 盘点我过去 24 小时 / 本周的高价值产出，去重脱敏落盘并给我一份审阅清单」
- 「基于我的成长库索引，帮我整理本周周报 / 本季度述职总结」
- 「按产品增长 / AI Agent 架构 / 运营负责人方向，从成长库二次提炼 4 条精炼的 STAR 简历亮点」
- 「挑我最近做过的 3 个最难决策，扮演面试官/晋升评委逐题追问拷打我」
- 「帮我巡检瘦身一下 `fly-and-learn` 成长库，列出低价值可删、重复可合并的条目和断链」

---

## 开源协议

[MIT](../../LICENSE)
