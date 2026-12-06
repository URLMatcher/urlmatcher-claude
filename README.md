# URLMatcher for Claude

URLMatcher connects Claude to your website’s crawl data, Google Search Console performance, and saved migration checks. Ask a question about a site or a specific URL to see which pages are affected, when the issue was measured, and what to check next.

**Audit technical SEO.** Ask which pages in your latest completed crawl are missing a title or H1, which have little text, or which return a 404. For a broken link, trace it back to the pages that point to it so you know where to make the edit.

**Find internal linking opportunities.** Identify pages with few incoming internal links. Pick a page you want to make easier to find and review relevant places on your site that could link to it. Where a link analysis identifies a suitable passage, Claude can show the source page, the passage, and the proposed destination together.

**Understand changes in organic search.** Connect your Google Search Console property to compare clicks, impressions, and average position by page or search query across two date ranges. If a landing page lost clicks, ask which queries contributed most to the decline and whether their impressions or average positions also changed.

**Review a website migration.** Open a saved migration check to see which old URLs were tested, where they redirected, and which findings still need attention. Ask Claude to prioritize blockers, explain the observed behavior for an individual URL, or review whether a shared destination is relevant for several old pages. Where Search Console data is available, investigate changes in clicks and queries after launch.

Sign in to URLMatcher and choose the project you want to inspect. The plugin includes two guided workflows for site audits and migration reviews. You can revisit saved results without starting another crawl. New crawls and link analyses may use your account allowances.

[Setup for Claude](#setup) · [URLMatcher guide](https://urlmatcher.com/features/claude)

## Questions to try

- Which URLs returned a 404 in my latest crawl, and which pages still link to them?
- Which pages could link to this landing page? Show me the relevant passage on each source page.
- This page lost clicks last month. Which queries contributed most, and how did their impressions and average positions change?
- Which redirect issues from our migration are still open? Show me the affected URLs and what to check first.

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
