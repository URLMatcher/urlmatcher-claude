# URLMatcher for Claude

Use your own crawl findings, internal link graph and Google Search Console data in Claude. The Claude Code plugin includes a [site review](plugins/urlmatcher/skills/site-review/SKILL.md) and a [migration review](plugins/urlmatcher/skills/migration-review/SKILL.md).

## Connect Claude

[URLMatcher for Claude and Claude Code](https://urlmatcher.com/features/claude)

**Claude on the web or desktop.** Open **Settings → Connectors → Add custom connector**, name it **URLMatcher**, and paste the following server URL. Select **Connect** and sign in to URLMatcher.

```text
https://api.urlmatcher.com/functions/v1/mcp
```

**Claude Code.** Run these commands in Claude Code. For a local checkout, substitute the absolute repository path in the first command.

```text
/plugin marketplace add URLMatcher/urlmatcher-claude
/plugin install urlmatcher@urlmatcher-claude
/reload-plugins
/mcp
```

In the MCP menu, select URLMatcher and authenticate. The plugin includes workflows for everyday site audits and migration reviews. For a connection without the plugin, run `claude mcp add --transport http urlmatcher https://api.urlmatcher.com/functions/v1/mcp` and authenticate from `/mcp`.

## Try a site review

- “Which pages in my latest completed crawl have a missing title or H1?”
- “Find a page with few internal links and show where a relevant link could fit.”
- “Which queries lost clicks compared with last month?”

Select a project you own. Search performance requires a connected Search Console property. Starting crawls or analyses can use your account allowances.

[Claude setup and examples](https://urlmatcher.com/features/claude) · [URLMatcher](https://urlmatcher.com/) · [Open your projects](https://app.urlmatcher.com) · [Support](https://urlmatcher.com/contact) · [Privacy](https://urlmatcher.com/privacy) · [Terms](https://urlmatcher.com/terms)
