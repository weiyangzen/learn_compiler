# Research: sources/perfetto/src/perfetto_cmd/perfetto_cmd_android.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/perfetto_cmd_android.cc`
- Purpose: Android-only extensions for incidentd and framework reporting plus config extraction from existing traces.
- Important symbols: `SaveTraceIntoIncidentOrCrash`, `ReportTraceToAndroidFramework`, `SaveOutputToIncidentTraceOrCrash`, `CreateUnlinkedTmpFile`, `ParseTraceConfigFromMmapedTrace`. `kTrustedUid = 9999` filters which embedded trace configs are trusted.
- Dependencies/integration: lazy-loads Android internal reporting APIs, uses `sendfile` for staging incident traces, consults trace packets via pbzero decoding, and reuses CLI UUID/statsd logging.
- Risks/study notes: trust model is explicit: only trace packets authored by traced’s UID may supply reusable trace config. `sendfile` loop is guarded by CPU-time timeout, not wall time; failures are fatal. The parser returns the first trusted `trace_config` packet it finds, not a merged view.
