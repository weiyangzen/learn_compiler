# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/interactions.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/interactions.sql`
Purpose: aggregates several Chrome “critical user interaction” types into one table. Important symbols: `chrome_interactions` unioning `chrome_page_loads`, `chrome_startups`, and `chrome_web_content_interactions` into `(scoped_id, type, name, ts, dur)`. Dependencies: included modules `chrome.page_loads`, `chrome.startups`, `chrome.web_content_interactions`. Integration role: generic interaction index for higher-level reporting across different CUI types. Risks/study notes: `scoped_id` is only unique within `type`, as the comments warn; duration semantics differ by source table.
