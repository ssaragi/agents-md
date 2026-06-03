<!-- markdownlint-disable MD033 MD041 -->
<div align="right">
  <strong>English</strong> | <a href="./README.ko.md">한국어</a>
</div>

# agents-md

Agent-agnostic instructions for AI agents. A single `AGENTS.md` provides shared rules across Claude Code, Gemini CLI, and other tools.

## What is this

`AGENTS.md` is an open standard under the Linux Foundation (AAIF), read natively by Claude Code, Codex, Cursor, Copilot, Gemini CLI, Aider, Windsurf, Zed, and more. This repo version-controls that source of truth.

> Note: this repo holds the **instruction file**, not subagent definitions. Claude Code subagents and other tool-specific extensions live in [`agent-extensions`](https://github.com/ssaragi/agent-extensions).

- **Passive context** (always applied): security guardrails, formatting rules, standing conventions → `AGENTS.md`
- Specialized, on-demand workflows → skills, see [`skills`](https://github.com/ssaragi/skills)
- Tool-specific config (MCP, hooks, permissions) → [`agent-extensions`](https://github.com/ssaragi/agent-extensions)

## Structure

```text
agents-md/
├── AGENTS.md      # canonical instructions
├── README.md
└── README.ko.md
```

## Usage

```bash
# User-global
cp AGENTS.md ~/.agents/AGENTS.md

# Per-project
cp AGENTS.md <project>/AGENTS.md
```

Most modern tools read `AGENTS.md` directly. For tools that expect their own filename, alias it:

```bash
ln -sf AGENTS.md CLAUDE.md     # older Claude Code
ln -sf AGENTS.md GEMINI.md     # Gemini CLI (shared rules)
```

## What goes where

Keep **only rules common to every tool** in `AGENTS.md`. Tool-specific overrides go in their own files.

| Location | Purpose |
| --- | --- |
| `AGENTS.md` (this repo) | Shared conventions — all agents |
| `CLAUDE.md` | Claude-specific overrides |
| `GEMINI.md` | Gemini-specific overrides |

## Related repositories

| Repository | Role |
| --- | --- |
| [skills](https://github.com/ssaragi/skills) | Pure SKILL.md skills (cross-agent + skills.sh) |
| [agent-extensions](https://github.com/ssaragi/agent-extensions) | Per-tool extensions (Claude / Gemini / Ollama) |
| [claude-marketplace](https://github.com/ssaragi/claude-marketplace) | Claude plugin marketplace catalog |

## License

MIT — see [LICENSE](./LICENSE).
