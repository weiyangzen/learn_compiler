# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_parser.h

Source group: `group-007508-1ddf596208ba`
Grouped report: `Docs/researches/groups/group-007508-1ddf596208ba_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_parser.h`
Purpose: declaration of `FtraceParser`, its parsing entrypoints, subsystem-specific handlers, and all cached state used while ingesting ftrace packets.

Important symbols/configuration:
- Public API is small: `ParseFtraceStats`, `ParseFtraceEvent`, and compact scheduler helpers `ParseInlineSchedSwitch` / `ParseInlineSchedWaking`.
- Private API mirrors the implementation’s event families; the header serves as a catalog of supported ftrace event types/subsystems.
- Member layout reveals design choices:
  - embedded tracker objects for DRM/GPU/I2C/thermal/video/display/etc.
  - many cached `StringId`s for hot-path arg/category/name reuse
  - per-trace mutable maps for network byte totals, CMA migration info, TCP stream IDs, wakelock refcounts, RPM active tracks, android_fs begin/end matching
  - drop-window state and `preserve_ftrace_buffer_`
- `FtraceMessageStrings` caches raw-table field names per ftrace descriptor; `MmEventCounterNames` caches string IDs for mm counter series.

Dependencies:
- Depends on common importer infrastructure, generated descriptor metadata, pbzero field API, tracker types, and trace storage/context types.
- Requires `PacketSequenceStateGeneration` for symbolized fields.

Integration role:
- Defines the parser as a long-lived context-owned component that orchestrates many narrower trackers but retains cross-event state locally when pairing or aggregation is parser-specific.
- The header makes clear that some functionality is delegated out (e.g. DRM, V4L2), while many event families remain implemented directly here.

Risks:
- Large private surface makes the class hard to reason about and expensive to evolve.
- State is spread across many unrelated maps/counters, so thread safety is clearly not a goal; this parser assumes single-threaded trace ingestion.
- Header/implementation drift is a maintenance risk in a class with this many specialized parse functions.

Study notes:
- Use the member list as a map of which event families are first-class in this importer.
- The cached state fields at the bottom are the quickest way to identify which events need cross-packet correlation versus pure one-shot decoding.
- Compare this header with `ftrace_parser.cc` when tracing a specific event path; the method names are direct.
