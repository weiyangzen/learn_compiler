# Research: sources/perfetto/include/perfetto/public/track_event.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/public/track_event.h`
Central public C track-event support header combining category lifecycle, track registration, flow IDs, low-level packet emission helpers, and interning utilities. Important symbols include `PerfettoTeCategory`, `PerfettoTeRegisteredTrack`, UUID helpers, descriptor fill/register functions, `PerfettoTeFlow`, dynamic-category shim, low-level iterator/packet APIs, and `PerfettoTeLlInternContext` helpers for lazily writing `InternedData`. Dependencies span ABI headers, public data-source support, FNV-1a hashing, proto message writers, generated C proto headers, and `thread_utils.h`; it sits directly beneath `te_category_macros.h`/`te_macros.h`. Risks/study notes: registered tracks own malloc’d serialized descriptors that must be unregistered; UUID formulas are part of observable identity; `PerfettoTeLlInternDbgArgName` appears to write through `EventName`/`event_names` rather than a debug-annotation-specific message type, which is worth verifying against the actual `InternedData` schema.
