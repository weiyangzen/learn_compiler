# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_processes.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_processes.sql`
- Purpose: canonicalizes Chrome processes/threads across trace types and derives a consistent `process_type` / `canonical_name`.
- Important symbols: `all_chrome_processes`, `all_chrome_threads`, `chrome_subprocess_types`, `chrome_process`, `chrome_thread`.
- Dependencies/integration: driven by `chrome.process_type` args on process descriptors; foundational for many Chrome metrics.
- Risks/study notes: sandbox typing heuristics depend on main-thread names matching `Cr*Main`; traces lacking Chromium track-event descriptors will be incomplete.
