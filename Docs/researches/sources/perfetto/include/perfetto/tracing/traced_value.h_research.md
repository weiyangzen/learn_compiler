# Research: sources/perfetto/include/perfetto/tracing/traced_value.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/traced_value.h`
- Purpose: JSON-like untyped structured trace writer for debug annotations and generic argument serialization.
- Important symbols: `TracedValue`, `TracedArray`, `TracedDictionary`, `WriteIntoTracedValue`, many `TraceFormatTraits` specializations, SFINAE priority-based `WriteImpl`, `CreateTracedValueFromProto`.
- Dependencies/integration: built on `DebugAnnotation` pbzero messages, `CheckedScope`, `TracedProto`, and optional `EventContext` for interning-aware paths.
- Risks/study notes: scope rules are strict and debug-checked; only one active nested scope may be used at a time. Serialization extensibility is broad but template resolution is complex. The API intentionally rejects incomplete types and unsupported values at compile time.
