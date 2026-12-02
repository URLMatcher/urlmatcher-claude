---
name: site-review
description: Audit technical SEO, investigate 404s, find relevant internal links and compare Google Search Console rankings and clicks for a website.
---

Identify the requested site with `projects_list`. For a technical audit, use `project_crawls_list` to select a completed crawl. Report its finish date. Inspect `project_issues_list` and use `project_issue_urls_list` for the URLs behind a finding. Distinguish missing measurements from a count of zero.

For a content review, use crawl findings such as thin_content, missing_titles and missing_h1. Inspect individual pages and compare search performance where available. Treat word count as a reason to inspect the page, not a judgment of its quality.

For underlinked pages, inspect the crawl's low-inlink findings. For a requested link opportunity analysis, use `link_opportunities_find` for the selected targets. For broken URLs, distinguish measured 404s from suggested redirect destinations. Reuse an existing analysis via `analyses_list` and `analysis_get` where available. Fresh analyses can use account credits.

For ranking or traffic changes, identify the connected property with `gsc_connection_get` and compare the requested date ranges with `gsc_search_analytics_query`. Use the same dimensions and filters in both periods. Report query, page, clicks, impressions and average position as appropriate. A position from Search Console is an average over impressions. Include the dates and property in the answer.
