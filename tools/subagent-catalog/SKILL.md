---
name: subagent-catalog
description: "Browse, search, and fetch subagents from the awesome-claude-code-subagents catalog. Use when the user wants to find, discover, list, install, or download a subagent by name, category, or capability (e.g., 'find a kubernetes agent', 'list all review agents', 'get the code-reviewer definition', 'refresh the catalog cache')."
argument-hint: "[search|fetch|list|invalidate] [query]"
allowed-tools: Bash(source *) Bash(curl *) Bash(grep *) Bash(cat *) Bash(mkdir *) Bash(mv *) Bash(rm *) Bash(date *) Bash(mktemp *) Read
---

# Subagent Catalog

Unified entrypoint for the awesome-claude-code-subagents catalog. Dispatches to one of four actions based on the first argument: `search`, `fetch`, `list`, or `invalidate`.

## Input

`$ARGUMENTS` — first token is the action, the rest is the action's query.

| `$ARGUMENTS`                        | Action                              |
|-------------------------------------|-------------------------------------|
| `search <query>`                    | Find agents by name/desc/category   |
| `fetch <name\|path\|url>`           | Get full agent definition           |
| `list`                              | Browse every category and agent     |
| `invalidate` (opt. `--fetch`)       | Clear (and optionally refresh) cache|
| *(empty)*                           | Print this help                     |

If `$ARGUMENTS[0]` is missing or not one of the four verbs, print the table above and stop.

## Setup (runs before every action)

Source the shared helpers once. `${CLAUDE_SKILL_DIR}` resolves to this skill's directory, so the command works regardless of where the skill is installed (personal, project, or plugin).

```bash
source "${CLAUDE_SKILL_DIR}/config.sh"
```

After sourcing, these functions and variables are available:

- `subagent_catalog_ensure_cache` — refresh if stale, fall back to stale cache on network failure
- `subagent_catalog_refresh_cache` — force a fetch
- `subagent_catalog_invalidate_cache` — delete the cache file
- `subagent_catalog_log_error` — stderr log helper
- `$SUBAGENT_CATALOG_CACHE_FILE` — path to cached `README.md`
- `$SUBAGENT_CATALOG_REPO_URL` — raw GitHub base URL

## Action: search

Triggered when `$ARGUMENTS[0] == "search"`. Query = `$ARGUMENTS` minus the first token.

1. Ensure cache is fresh:
   ```bash
   subagent_catalog_ensure_cache
   ```
2. Case-insensitive substring match across agent names, descriptions, and category headers inside `$SUBAGENT_CATALOG_CACHE_FILE`.
3. Format each hit as a Markdown table row: `| [name](github-url) | description |`. Resolve the GitHub URL against `$SUBAGENT_CATALOG_REPO_URL` + the relative path from the catalog link.
4. Edge cases:
   - No matches → suggest related terms or `/subagent-catalog list`.
   - Too many matches (>20) → ask the user to narrow the query.
   - Category hit → show all agents under that category.
5. Close with: `→ use /subagent-catalog fetch <name> to get the full definition`.

## Action: fetch

Triggered when `$ARGUMENTS[0] == "fetch"`. Target = `$ARGUMENTS[1]` (agent name, relative path, or full GitHub URL).

1. Ensure cache and resolve the relative path:
   ```bash
   subagent_catalog_ensure_cache
   grep -iF "$TARGET" "$SUBAGENT_CATALOG_CACHE_FILE"
   ```
   Extract the path from the first `[**name**](path)` match.
2. Fetch the raw definition atomically:
   ```bash
   tmp_file=$(mktemp)
   if curl -sf "$SUBAGENT_CATALOG_REPO_URL/$PATH" -o "$tmp_file"; then
     cat "$tmp_file"
     rm -f "$tmp_file"
   else
     rm -f "$tmp_file"
     subagent_catalog_log_error "failed to fetch. try /subagent-catalog search first"
   fi
   ```
3. Display the definition, then offer the user three next steps:
   1. Save to `~/.claude/agents/<name>.md`
   2. Customize for the current project (drop in `.claude/agents/`)
   3. Spawn as a `Task` subagent for the current turn
4. Error handling:
   | Error             | Suggestion                                         |
   |-------------------|----------------------------------------------------|
   | Not found         | `/subagent-catalog search <partial-name>`          |
   | Multiple matches  | List them, ask the user to disambiguate            |
   | Network error     | Check connection and retry                         |

## Action: list

Triggered when `$ARGUMENTS[0] == "list"`. No further arguments.

1. Ensure cache:
   ```bash
   subagent_catalog_ensure_cache
   ```
2. Extract category headers and agent entries:
   ```bash
   grep -E "^### \[|^- \[\*\*" "$SUBAGENT_CATALOG_CACHE_FILE"
   ```
3. Render a compact, scannable grouping — one line per category, comma-separated agents:
   ```
   ### 01. Core Development
   api-designer, backend-developer, frontend-developer, fullstack-developer, ...

   ### 02. Language Specialists
   typescript-pro, python-pro, rust-engineer, golang-pro, ...
   ```
4. Close with pointers to `/subagent-catalog search <query>` and `/subagent-catalog fetch <name>`.

## Action: invalidate

Triggered when `$ARGUMENTS[0] == "invalidate"`. Optional flag: `--fetch` in the remaining arguments forces an immediate refresh.

```bash
subagent_catalog_invalidate_cache
if [[ " $ARGUMENTS " == *" --fetch "* ]]; then
  subagent_catalog_refresh_cache
fi
```

Report:
- Invalidated only → "cache invalidated. next search/fetch will pull fresh data."
- Invalidated + refreshed → "cache invalidated and refreshed with latest catalog."

Use this when the upstream repo has new agents, when results feel stale, or when the cache looks corrupted.

## Cache

- Location: `~/.claude/cache/subagent-catalog.md`
- TTL: 12 hours (configurable in `config.sh`)
- On network failure, `subagent_catalog_ensure_cache` falls back to the stale cache and warns the user to run `/subagent-catalog invalidate --fetch`.

## Additional resources

The four action-specific command files remain in this directory as detailed playbooks and reference material:

- [search.md](search.md) — extended search heuristics and query examples
- [fetch.md](fetch.md) — progress checklist and error-handling matrix for fetch
- [list.md](list.md) — full listing format
- [invalidate.md](invalidate.md) — invalidate/refresh details

Load any of them when you need more depth than this file covers.
