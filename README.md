# Tavily MCP Skills

[![skills.sh](https://skills.sh/b/minhngoc25a/tavily-mcp-skills)](https://skills.sh/minhngoc25a/tavily-mcp-skills)

Claude Code skills for using a local Tavily MCP server.

This repo mirrors the Tavily CLI skills where the same capability is available through the local MCP tools:

- `tavily-mcp` - overview and routing guidance
- `tavily-mcp-search` - web search
- `tavily-mcp-extract` - clean content extraction from URLs
- `tavily-mcp-map` - URL discovery for a site
- `tavily-mcp-crawl` - multi-page site crawling and extraction
- `tavily-mcp-research` - AI-powered research reports

## Prerequisites

Claude Code must have the Tavily MCP server configured and connected so these tools are available:

- `mcp__tavily-mcp__tavily_search`
- `mcp__tavily-mcp__tavily_extract`
- `mcp__tavily-mcp__tavily_map`
- `mcp__tavily-mcp__tavily_crawl`
- `mcp__tavily-mcp__tavily_research`

These skills do not install or authenticate the Tavily CLI. They are for MCP tool use only.

## Workflow

Start with the smallest tool that answers the request:

1. Search when you need to find pages or answer a quick current-information question.
2. Extract when you already have URLs and need clean page content.
3. Map when you know a site but need to discover the right URLs.
4. Crawl when you need content from many pages on a site or section.
5. Research when the user needs synthesized, multi-source analysis.
