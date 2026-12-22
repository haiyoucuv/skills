<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/brand-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/brand-light.png" />
  <img alt="haiyoucuv" src="./assets/brand-light.png" width="220" />
</picture>

# haiyoucuv/skills

**精选、零依赖的开源 Agent Skills（标准 `SKILL.md` 规范），让 AI 协作沉淀为长期能力。**

兼容 **Antigravity、Claude Code、Cursor、Codex CLI、Gemini CLI、Pi、Windsurf** 等 50+ AI 工具。

[English](./README.md) · **简体中文**

[![GitHub Stars](https://img.shields.io/github/stars/haiyoucuv/skills?style=flat-square&logo=github&color=4f46e5)](https://github.com/haiyoucuv/skills/stargazers)
[![skills.sh](https://img.shields.io/badge/skills.sh-CLI%20一键安装-06b6d4?style=flat-square)](https://skills.sh/haiyoucuv/skills/fly-and-learn)
[![Agent Skills Standard](https://img.shields.io/badge/standard-agentskills.io-6366f1?style=flat-square)](https://agentskills.io)
[![Zero Dependencies](https://img.shields.io/badge/runtime-纯%20Markdown%20零依赖-10b981?style=flat-square)](./skills/fly-and-learn/README.zh-CN.md)
[![License: MIT](https://img.shields.io/github/license/haiyoucuv/skills?style=flat-square)](./LICENSE)

</div>

---

## 一键安装（通过 [`skills.sh`](https://skills.sh/haiyoucuv/skills/fly-and-learn)）

```bash
# 安装单个技能（推荐）
npx skills add haiyoucuv/skills --skill fly-and-learn

# 或安装本仓库全部技能
npx skills add haiyoucuv/skills
```

> **电脑没装 Node.js / Python？** 适合财务、产品、运营、法务、咨询等非研发职场人：本仓库所有技能均为 **100% 纯 Markdown、零运行环境依赖**，直接下载 `skills/<skill-name>/` 文件夹复制到全局目录（如 `~/.agents/skills/`）即可开箱使用。

---

## 核心技能：`fly-and-learn`（飞速交付，不忘沉淀）

> **用 AI Agent 交付快到起飞，周二啃下的难题周五就忘光了；到了周报、述职、晋升答辩或面试，却讲不清背后的权衡、根因与数据。**

<div align="center">
  <img src="./assets/preview-zh.png" width="100%" alt="fly-and-learn 效果预览：按日期分档的总索引表 INDEX.md 与面试/答辩反向拷打模式" />
</div>

### 五大工作模式（全行业通用，零配置即用）

1. **`Capture`（实时沉淀 & 日/周批量自动盘点）** — 自动过滤日常流水账，只沉淀经验证的 5 类高价值产出（关键决策与权衡、量化提效与增长、深度复盘与永久防线、0→1 体系/工作流、可迁移方法论），重点捕捉**人类纠偏 AI 时的稀缺领域判断力**；既支持单次任务后随手记录，也支持**按日/按周批量回溯盘点（Digest）**，按 `entries/YYYY/YYYY-MM/` 独立建档并自动更新 `INDEX.md`，每条自带**「30 秒口述版」**和**「高频追问」**。
2. **`Review`（周报 / 月报 / 季度与年度述职）** — 先扫 `INDEX.md` 按日期和 `impact` 筛选、沿 `related` 串联项目主线，一键输出面向管理者的结果汇报（自动把专业黑话翻译成业务价值）。
3. **`Resume`（定向简历与晋升材料二次提炼）** — 沉淀阶段不强压字数，完整保留背景与证据；需要投简历或写述职材料时，再按目标岗位和篇幅**二次提炼**为严谨可验证的 STAR 亮点。
4. **`Drill`（面试 / 述职答辩反向拷打）** — 挑出你最近靠 AI 交付的 1~3 个最难决策，扮演资深面试官或晋升评委逐题追问，把 Agent 干的活真正内化成你的个人实力。
5. **`Lint`（定期巡检、查重合并与瘦身）** — 扫描 `INDEX.md` 与全库文档，自动标出低价值基础常识、与主条目高度重合的冗余记录、缺失的 `related` 因果链、断链与细微脱敏漏网，让成长库越用越精炼。

---

## 与同类方案的核心差异

| 维度 | **`fly-and-learn`** | 手动记笔记（Notion / Obsidian） | AI 记忆插件（`claude-mem` / `basic-memory`） | Git 周报工具（`bragdoc`） |
| :--- | :---: | :---: | :---: | :---: |
| **全行业通用**（研发/产品/运营/财务/法务/咨询） | **支持** | 支持 | 偏程序员 | 仅限 Git 开发者 |
| **面向「人的内化与成长」**（30 秒口述 + 反向拷打） | **内置** | 全靠自觉 | 否（只喂给 AI 读） | 否 |
| **零环境依赖**（无需 Node.js / Python / 数据库 / MCP） | **纯 Markdown** | 需独立软件 | 需 MCP / 数据库 | 需 CLI / Git |
| **索引先行 + 按日期分档**（`INDEX.md` + YAML + `related`） | **原生支持** | 需手动维护 | 向量 / 图库 | 应用数据库 |
| **强制隐私脱敏 + 业务仓物理隔离** | **内置红线** | 靠人工 | 视工具而定 | 本地 Git |
| **内置定期查重合并瘦身（`Lint` 模式）** | **支持** | 靠人工 | 极少 | 否 |

---

## 技能清单

| 技能 | 简介 | 详细文档 | 安装命令 |
| :--- | :--- | :---: | :--- |
| **`fly-and-learn`** | 全行业通用的按日期分档可索引个人成长库：去噪沉淀、周期周报述职、简历二次提炼、面试/答辩反向拷打、定期查重瘦身。 | [中文](./skills/fly-and-learn/README.zh-CN.md) · [English](./skills/fly-and-learn/README.md) | `npx skills add haiyoucuv/skills --skill fly-and-learn` |

---

## 个人成长库目录结构（Obsidian & Git 原生兼容）

```text
<你的个人成长库>/
├── INDEX.md                                 # 总索引表（按日期倒序，AI 检索先扫此表）
├── entries/
│   └── YYYY/
│       └── YYYY-MM/
│           └── YYYY-MM-DD-<slug>.md         # 按日期拆分的原子文档（含 YAML 元数据与 30 秒口述）
├── weekly/
│   └── YYYY/
│       └── YYYY-Www.md                      # 按周汇总（相对链接指向对应 entries/）
└── outputs/
    └── career-highlights.md                 # 滚动素材库 & 二次提炼的简历/述职草稿
```

### 省心托管：平时零打扰，每天 / 每周只需看一眼（Batch Digest）

如果不想在干活时被打断，只想**每天晚上或每周五花 30 秒审阅一次自动沉淀的结果**，直接把你工具自带的定时功能指向 `fly-and-learn` 即可（依然零额外插件）：

- **Antigravity（`/automation`）/ Claude Code（`/schedule` 或 `/loop`）/ 系统定时任务**：设在每天 20:00 或每周五 17:30，提示词直接填：
  > 「用 `fly-and-learn` 盘点我过去 24 小时（或本周）经验证的高价值工作产出，对照 `INDEX.md` 去重并过门禁脱敏落盘，更新周报，最后给我一份 1 屏审阅清单。」
- **零定时懒人用法**：平时完全不管，每周五下班前敲上面这一句话，30 秒扫一眼结果即可。

### 可选：开启全会话自动评估触发（高门槛、零打扰）

将下面 3 行克制版规则放入对应工具的全局常驻规则中——**Antigravity**（`~/.gemini/config/rules/fly-and-learn.md`）、**Claude Code**（`~/.claude/CLAUDE.md`）、**Codex**（`~/.codex/AGENTS.md`）或 **Cursor**（User Rules / `.cursorrules`）：

```markdown
## Fly and Learn（高门槛个人成长沉淀）
- 仅在完成并验证通过真正高价值的产出（关键决策与权衡、明显量化提效、深坑根因防线、0-to-1 体系/工作流，或人类明显纠偏 AI 的瞬间）时，在回复末尾用最多一行简短询问是否调用 `fly-and-learn` 记录，不擅自静默落盘。
- 日常开发、普通问答、小修小补、改文档或未验证猜想一律保持静默（宁漏勿滥）。
```

---

## 支持与贡献

如果 `fly-and-learn` 帮你把飞速的 AI 协作沉淀成了长期的个人职业资产，欢迎顺手点一个 **Star**，让更多职场人和开发者在 GitHub 与 [`skills.sh`](https://skills.sh/haiyoucuv/skills/fly-and-learn) 发现它。

欢迎提 Issue 或 PR 分享更多行业的价值门禁与模板经验！

## 开源协议

[MIT](./LICENSE)
