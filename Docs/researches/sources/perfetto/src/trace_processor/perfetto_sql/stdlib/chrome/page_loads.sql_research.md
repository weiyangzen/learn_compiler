# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/page_loads.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/page_loads.sql`
Purpose: builds a page-load metrics table keyed by navigation id and browser process. Important symbols: view `_fcp_metrics`, function `_page_load_metrics(event_name)`, and final `chrome_page_loads` with FCP/LCP, DOMContentLoaded, load, and user timing marks. Dependencies: `process_slice`, `extract_arg`, and `slices.with_context`; joins use `(navigation_id, browser_upid)`. Integration role: canonical relational summary of Chrome page-load timing events. Risks/study notes: file explicitly warns navigation ids are not globally unique across Chrome instances; `id` is a synthetic row number ordered by FCP timestamp, not a stable trace identifier.
