# URLMatcher for Claude

Audit technical SEO, check page titles and headings, find broken links and internal link opportunities, analyze Google Search Console performance, and review redirects and site migrations.

[Setup for Claude](#setup) · [URLMatcher guide](https://urlmatcher.com/features/claude)

## Questions to try

| Task | Prompt |
| --- | --- |
| Review on-page issues | Which pages have a missing title or H1 in my latest crawl? Show their URLs. |
| Fix broken links | Which URLs returned a 404, and which pages link to them? |
| Improve internal links | Find a page with few inlinks and show a relevant source passage where I could add a link. |
| Investigate search performance | Compare this page’s clicks, impressions and average position over the last two complete months. |
| Check a migration | Show the affected URLs and redirect findings from my saved migration check. |

Crawl questions use a completed URLMatcher crawl. For search performance, connect the site's Google Search Console property in URLMatcher. A new crawl or link analysis may use your account allowances.

## Setup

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

[URLMatcher](https://urlmatcher.com/) · [Open your projects](https://app.urlmatcher.com) · [Support](https://urlmatcher.com/contact) · [Privacy](https://urlmatcher.com/privacy) · [Terms](https://urlmatcher.com/terms)
