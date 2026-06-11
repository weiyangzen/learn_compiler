# Research: sources/perfetto/src/trace_processor/importers/ftrace/generic_ftrace_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/generic_ftrace_tracker.cc`
- Purpose: registers runtime ftrace descriptors for unknown tracepoints and optionally interprets a subset as “kernel track events” that map to slices/counters.
- Important symbols: `AddDescriptor` validates descriptor field count/type and interns field names/types into `GenericEvent`; `MatchTrackEventTemplate` looks for convention-driven fields such as `track_event_type`, `slice_name`, `counter_value`, `scope_tgid`, `scope_cpu`, or `scope_*`; `MaybeParseAsTrackEvent` resolves scope to thread/process/cpu/custom tracks and emits begin/end/instant slices or counters.
- Dependencies/integration: depends on descriptor pbzero types, `TraceStorage` string interning, `ProcessTracker`, `TrackTracker`, `SliceTracker`, `EventTracker`, and stats. Track blueprints encode the UI/storage identity for generated kernel track-event rows.
- Risks/study notes: descriptor rejection is strict (`>32` fields, unsupported schema type), so traces using richer schemas are ignored. Parsing assumes simple varint scope/value encodings and trusts some semantic fields (`tgid`, `cpu`) without further validation.
