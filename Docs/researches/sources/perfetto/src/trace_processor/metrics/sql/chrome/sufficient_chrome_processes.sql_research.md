# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/sufficient_chrome_processes.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/sufficient_chrome_processes.sql`
- Purpose: returns a boolean indicating whether the trace likely contains enough Chrome processes for input-latency style analysis.
- Important symbols: runs `chrome/chrome_processes.sql`; `sufficient_chrome_processes` checks for at least three grouped process names among Browser/Renderer/Gpu/package patterns.
- Dependencies/integration: small readiness/precondition metric for downstream Chrome analyses.
- Risks/study notes: comment admits the heuristic is imperfect, especially in system traces with background Chrome processes.
