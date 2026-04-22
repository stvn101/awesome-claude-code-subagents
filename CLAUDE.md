# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository is a curated catalog of **131 Claude Code subagents** organized across **10 categories**. Each subagent is a markdown file with YAML frontmatter that Claude Code loads as a specialized assistant. The repository is also shipped as a **Claude Code plugin marketplace**, with one plugin per category.

There is no application code to build or test - the "source" is the agent definitions themselves. CI validates plugin metadata, not code.

## Repository Structure

```
.
├── .claude-plugin/
│   └── marketplace.json              # Plugin marketplace manifest (one entry per category)
├── .github/workflows/
│   └── enforce-plugin-version-bump.yml  # CI: ensures versions bump on .md changes
├── categories/
│   ├── 01-core-development/          # 10 agents - backend, frontend, fullstack, mobile
│   ├── 02-language-specialists/      # 26 agents - TypeScript, Python, Go, Rust, etc.
│   ├── 03-infrastructure/            # 16 agents - DevOps, cloud, Kubernetes
│   ├── 04-quality-security/          # 14 agents - testing, security, code review
│   ├── 05-data-ai/                   # 12 agents - ML, data engineering, AI
│   ├── 06-developer-experience/      # 13 agents - tooling, DX, documentation
│   ├── 07-specialized-domains/       # 12 agents - blockchain, IoT, fintech, gaming
│   ├── 08-business-product/          # 11 agents - product, business analysis
│   ├── 09-meta-orchestration/        # 10 agents - multi-agent coordination
│   └── 10-research-analysis/         #  7 agents - research, search, analysis
│       ├── .claude-plugin/plugin.json   # Per-category plugin manifest (version + agent list)
│       ├── README.md                    # Category overview + Quick Selection Guide
│       └── <agent-name>.md              # Individual agent definitions
├── tools/
│   └── subagent-catalog/             # Claude Code skill for browsing/fetching agents
├── install-agents.sh                 # Interactive installer (local + remote modes)
├── CONTRIBUTING.md
└── README.md                         # Main catalog index with agent links
```

## Subagent File Format

```yaml
---
name: agent-name                      # kebab-case, matches filename
description: When to invoke this agent (used by Claude Code for auto-selection)
tools: Read, Write, Edit, Bash, Glob, Grep   # comma-separated tool allowlist
model: sonnet                         # opus | sonnet | haiku | inherit
---

You are a [senior role] specializing in [domain] with deep expertise in [stack]...

[Checklists, patterns, guidelines grouped by concern]

## Communication Protocol

### Mandatory Context Retrieval
Before implementing, acquire comprehensive system context...

```json
{
  "requesting_agent": "<agent-name>",
  "request_type": "get_<domain>_context",
  "payload": { "query": "..." }
}
```

## Development Workflow

### 1. <Phase name>
...

### 2. <Phase name>
...
```

### Tool Assignment by Role Type

| Role | Tools |
|------|-------|
| Read-only (reviewers, auditors) | `Read, Grep, Glob` |
| Research (analysts, researchers) | `Read, Grep, Glob, WebFetch, WebSearch` |
| Code writers (developers, engineers) | `Read, Write, Edit, Bash, Glob, Grep` |
| Documentation | `Read, Write, Edit, Glob, Grep, WebFetch, WebSearch` |

Keep each agent's permissions minimal. Users can extend via MCP servers or by editing the `tools` field.

### Model Field

Every agent routes to a Claude model via the `model` field. Current distribution: ~89 sonnet, ~22 haiku, ~20 opus.

| Model | Use for | Examples |
|-------|---------|----------|
| `opus` | Deep reasoning - architecture, security, financial logic | `security-auditor`, `architect-reviewer`, `fintech-engineer` |
| `sonnet` | Everyday coding - writing, debugging, refactoring | `python-pro`, `backend-developer`, `devops-engineer` |
| `haiku` | Quick tasks - docs, search, dependency checks | `documentation-engineer`, `seo-specialist`, `build-engineer` |
| `inherit` | Use whatever model the caller is running | — |

## Plugin Marketplace Architecture

The repo is consumable as a plugin marketplace. Each category is a separate plugin.

- **`.claude-plugin/marketplace.json`** - top-level manifest listing all 10 plugins (name, source path, version, keywords).
- **`categories/<N-name>/.claude-plugin/plugin.json`** - per-category manifest: version and explicit `agents` array listing every `.md` file.

Plugin names follow the `voltagent-*` convention (e.g., `voltagent-core-dev`, `voltagent-lang`, `voltagent-infra`).

### Version Bump Requirements (enforced by CI)

`.github/workflows/enforce-plugin-version-bump.yml` runs on PRs touching `categories/**` or `.claude-plugin/marketplace.json` and enforces two rules:

1. **If any `*.md` file in a category changes, that category's `plugin.json` version MUST be bumped.**
2. **The version in `marketplace.json` MUST match the version in the corresponding category `plugin.json`.**

When modifying an existing agent, always update both:
- `categories/<category>/.claude-plugin/plugin.json` → bump `version`
- `.claude-plugin/marketplace.json` → update the matching plugin entry's `version` to the same value

When adding a **new** agent file, also add its path to the `agents` array in the category's `plugin.json`.

## Contributing a New Subagent

Creating a new agent requires updating four places:

1. **Agent file** - `categories/<N-category>/<agent-name>.md` following the template above.
2. **Category README** - `categories/<N-category>/README.md`: add a detailed entry under "Available Subagents", update the "Quick Selection Guide" table, and (if relevant) "Common Technology Stacks".
3. **Main README** - `README.md`: add a bullet in the appropriate category section, alphabetical order:
   `- [**agent-name**](categories/<N-category>/<agent-name>.md) - Brief description`
4. **Plugin manifests**:
   - Append `"./<agent-name>.md"` to the `agents` array in `categories/<N-category>/.claude-plugin/plugin.json` AND bump its `version`.
   - Bump the matching plugin entry's `version` in `.claude-plugin/marketplace.json` to the same value.

## Tools

`tools/subagent-catalog/` is a Claude Code slash-command skill for browsing and fetching agents from this catalog remotely (with 12h cache). Commands:

- `/subagent-catalog:search <query>`
- `/subagent-catalog:fetch <name>`
- `/subagent-catalog:list`
- `/subagent-catalog:invalidate [--fetch]`

Install via `cp -r tools/subagent-catalog ~/.claude/commands/`.

## Installation Methods (for reference)

End users can install agents four ways - see README.md for details:

1. **Plugin marketplace** (recommended): `claude plugin marketplace add VoltAgent/awesome-claude-code-subagents` then `claude plugin install <plugin-name>`.
2. **Manual**: copy `.md` files to `~/.claude/agents/` (global) or `.claude/agents/` (project).
3. **Interactive installer**: `./install-agents.sh` after cloning.
4. **Standalone installer**: curl the script and run without cloning (uses GitHub API).

## Subagent Storage Precedence

| Type | Path | Scope | Precedence |
|------|------|-------|------------|
| Project | `.claude/agents/` | Current project only | Higher |
| Global | `~/.claude/agents/` | All projects | Lower |

Project subagents override global ones with the same name.

## Conventions Summary

- Filenames are kebab-case and match the `name:` field.
- Agents in README.md and category READMEs are listed in **alphabetical order** within each category.
- Keep `tools:` minimal for the agent's role.
- Every agent has a `model:` field - pick based on task complexity.
- Every edit to an agent file requires a version bump in both the category `plugin.json` and `marketplace.json`.
- There are no tests or build steps - correctness is reviewed via the agent content itself and enforced by the version-bump CI workflow.
