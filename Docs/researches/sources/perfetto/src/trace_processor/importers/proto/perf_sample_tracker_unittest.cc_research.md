# Research: sources/perfetto/src/trace_processor/importers/proto/perf_sample_tracker_unittest.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/perf_sample_tracker_unittest.cc`
- Purpose: validates track creation, naming rules, follower creation, session reuse, and process-sharding stats recording.
- Key symbols: `PerfSampleTrackerTest`, helpers `GetDimension`/`GetArg`, tests for counter/tracepoint/config names and followers.
- Dependencies/integration: inspects persisted track-table args/dimensions via `ArgExtractor`.
- Risks/study notes: tests define external naming behavior and confirm timebase-vs-follower annotation through `is_timebase`; final stats test appears to re-read the first session ids twice rather than comparing both sessions separately.
