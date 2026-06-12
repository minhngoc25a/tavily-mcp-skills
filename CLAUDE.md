# Project Guidance

This repo packages Claude Code skills for the local Tavily MCP server.

## Scope

Only include skills for Tavily capabilities exposed by the local MCP tools. Do not add Tavily CLI install/auth guidance or `tvly` command examples here.

Current MCP feature skills:

- `tavily-mcp-search` → `mcp__tavily-mcp__tavily_search`
- `tavily-mcp-extract` → `mcp__tavily-mcp__tavily_extract`
- `tavily-mcp-map` → `mcp__tavily-mcp__tavily_map`
- `tavily-mcp-crawl` → `mcp__tavily-mcp__tavily_crawl`
- `tavily-mcp-research` → `mcp__tavily-mcp__tavily_research`

## Publishing structure

Keep skills.sh/Claude plugin metadata in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`. The plugin metadata must point `skills` to `./skills/`.

Each skill lives at `skills/<skill-name>/SKILL.md` and must have frontmatter with `name`, `description`, and MCP-only `allowed-tools`.

## Validation

Before publishing, verify:

1. Metadata JSON parses.
2. Every `skills/*/SKILL.md` has complete frontmatter.
3. No CLI-only references remain, especially `tvly`, `curl -fsSL`, `pip install`, `uv tool install`, or `Bash(`.
