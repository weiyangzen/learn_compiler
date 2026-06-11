# Research: sources/perfetto/src/trace_redaction/redact_sched_events_integrationtest.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/redact_sched_events_integrationtest.cc`
- Purpose: integration test against real trace data to ensure switch comm redaction preserves names only for expected target-package tids.
- Setup: pipeline includes `FindPackageUid`, `CollectTimelineEvents`, and a single `RedactSchedEvents` configured with `ClearComms` and `AllowAll` waking filter; expected pid-to-name map is hardcoded from SQL comments over the fixture trace.
- Assertions: iterates redacted trace with pbzero decoders, checks every `sched_switch` `prev_comm` and `next_comm`; if pid is in expected map name must match, otherwise comm must be empty.
- Study notes/risk: test depends on stable fixture contents and thread naming in the trace; it validates integration with timeline collection rather than unit-level handler behavior.
