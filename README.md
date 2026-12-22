# haiyoucuv/skills

Open-source **Agent Skills** compatible with Antigravity, Claude Code, Cursor, Codex CLI, Gemini CLI, Pi, and other `SKILL.md`-compatible AI agents.

## Available Skills

| Skill | Description | Install |
| :--- | :--- | :--- |
| [**fly-and-learn**](./skills/fly-and-learn/README.md) ([中文](./skills/fly-and-learn/README.zh-CN.md)) | AI agents let you fly through work—don't let your growth be left behind. Turn verified work across any profession into a date-partitioned, indexable growth vault, periodic reviews, role-targeted resumes, interview/defense drills, and vault linting. | `npx skills add haiyoucuv/skills --skill fly-and-learn` |

## Installation

### Install a Single Skill

```bash
npx skills add haiyoucuv/skills --skill <skill-name>

# Example:
npx skills add haiyoucuv/skills --skill fly-and-learn
```

### Install All Skills

```bash
npx skills add haiyoucuv/skills
```

> **No Node.js installed?** Every skill in this repo is pure Markdown with zero runtime dependencies—you can download the folder under `skills/<skill-name>/` and copy it directly into your agent's global skills directory (see each skill's README for exact paths).

## License

[MIT](./LICENSE)
