---
name: migration-review
description: Review unresolved technical findings for a website migration using saved URLMatcher measurements. Use when someone asks what broke during a migration, which URLs are affected, or what to fix after launch.
---

Identify the requested site with `projects_list`. If multiple projects match, ask which to use. Use `migration_runs_list` to identify the relevant run for that project. Include the run date and measured scope in your answer.

Read `migration_repairs_list` for technical findings. Start with blockers, follow the returned cursor when needed, and keep warnings separate. For questions about lost queries or clicks, use `migration_findings_list` for Search Console evidence. Report the affected URLs, the observed change, the evidence date and the next action. When there is no measurement for a URL, say so.

Several old URLs can legitimately redirect to the same relevant destination. Assess destination relevance and the observed redirect behavior. A saved report can be reviewed without starting a new crawl or changing redirect decisions.
