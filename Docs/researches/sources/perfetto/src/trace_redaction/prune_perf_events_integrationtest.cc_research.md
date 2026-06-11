# Research: sources/perfetto/src/trace_redaction/prune_perf_events_integrationtest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/prune_perf_events_integrationtest.cc`
- Purpose: integration test that redacted traces keep only perf samples for the target process.
- Important symbols: fixture using `trace-redaction-perf-sample.pftrace`, SQL queries over `perf_sample`, `thread`, `process`.
- Dependencies: `TraceProcessor`, redactor default config, integration fixture.
- Integration role: verifies end-to-end interaction among clock collection, timeline/package resolution, and perf pruning.
- Risks/study notes: one test is disabled due to a known timeline bug (`b/446994151`), which is a visible signal that current pruning may under-retain valid target samples.
