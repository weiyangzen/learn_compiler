# Research: sources/perfetto/src/trace_processor/importers/json/json_trace_parser.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/json/json_trace_parser.cc`
- Purpose: semantic parser for sorted JSON trace events, systrace lines, async/flow events, counters, metadata, thread-state rows, and legacy V8 profile-related signals.
- Important symbols: `ParseJsonPacket`, `ParseSystraceLine`, helper `MaybeExtractFlowIdentifier`, `AsyncSliceTypeForPhase`, `MaybeAddFlow`, and constructor-interned sort-index/running string ids.
- Dependencies: process/cpu/event/flow/slice/track/track-compressor/stats trackers, systrace parser, storage tables, JSON arg flattener.
- Integration role: back-end for `JsonTraceTokenizer`; translates `JsonEvent` objects into Perfetto slices/counters/flow/thread-state metadata.
- Risks: many malformed cases only increment stats and return; string-valued pid/tid are intentionally abused as interned string ids for “compact” traces, which is convenient but brittle. Metadata parsing quietly ignores unknown keys and event shapes.
- Study notes: thread-state `'T'` events can also populate `sched_slice_table` when state is `"Running"` with a CPU arg; async legacy events are normalized via `TrackCompressor`.
