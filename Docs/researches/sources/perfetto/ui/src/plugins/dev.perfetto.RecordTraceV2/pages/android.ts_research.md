# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/android.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/android.ts`
- Purpose: Android-specific probes for atrace, logcat, frame timeline, game interventions, network tracing, and statsd atoms.
- Important symbols/config: `atrace()`, `logcat()`, `frameTimeline()`, `gameInterventions()`, `netTracing()`, `statsdAtoms()`, large `ATRACE_CATEGORIES` preset map.
- Dependencies/integration: relies on protobuf enums, `splitLinesNonEmpty()`, sliders/toggles/textareas/multiselect widgets, `TraceConfigBuilder` helpers.
- Risks/study notes: raw statsd atom IDs are `parseInt()`ed without validation; atrace “all apps” disables the text area via widget attrs mutation.
