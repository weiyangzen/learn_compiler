# Research: sources/perfetto/src/trace_redaction/collect_frame_cookies_integrationtest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_frame_cookies_integrationtest.cc`
- Purpose: validates that redaction of a real trace retains only frame timeline data for one target package/pid.
- Important symbols: trace fixture setup using `trace-redaction-api-capture.pftrace`, SQL queries against `actual_frame_timeline_slice` and `expected_frame_timeline_slice`.
- Dependencies: `TraceProcessor`, integration fixture, status matchers.
- Integration role: cross-checks packet-level cookie filtering via higher-level trace-processor tables after redaction.
- Risks/study notes: verifies both actual and expected frame tracks and overlapping timelines; does not expose which exact primitives were composed by default redactor configuration.
