# Research: sources/perfetto/src/trace_redaction/scrub_process_stats_integrationtest.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/scrub_process_stats_integrationtest.cc`
- Purpose: validates that process-stats redaction keeps only stats rows for the target package in a real trace.
- Setup: pipeline is intentionally small: `CollectTimelineEvents` plus `ScrubProcessStats` with `ConnectedToPackage`; `package_uid` is set directly from fixture constant.
- Assertions: `VerifyTraceStats` hardcodes the original trace pid set as a canary against fixture drift; `OnlyKeepsStatsForPackage` expects exactly one remaining pid (`7105`) after redaction.
- Risks/study notes: because the canary enumerates many exact pids, any fixture update will require manual list maintenance before the behavior-specific test can pass again.
