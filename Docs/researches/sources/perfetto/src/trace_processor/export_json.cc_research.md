# Research: sources/perfetto/src/trace_processor/export_json.cc

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/export_json.cc`
- Purpose: main JSON trace exporter from `TraceStorage`/`TraceProcessorStorage` into Catapult-compatible trace-event JSON plus metadata, stats, flows, and memory dumps.
- Important symbols: `JsonExporter`, nested `TraceFormatWriter`, nested `ArgsBuilder`, `ExportJson` overloads, helper `LowerBoundIndex`, and numerous legacy event key constants. Export phases are sequenced in `JsonExporter::Export()`.
- Dependencies: heavy integration with storage tables, metadata/stats enums, args utilities, DOM/JSON parser/serializer, track blueprints, and process/thread/trace-file state. `FileWriter` adapts raw `FILE*` to `OutputWriter`.
- Integration role: this is the compatibility boundary from trace-processor internal tables to external Chrome/legacy JSON format. It handles pid/tid deduplication, legacy raw-event translation, async event ordering, label/metadata/argument filtering, and both OS/chrome memory dump shapes.
- Risks: very stateful and format-specific. Async event ordering is manually merged across three vectors and depends on subtle timestamp tie-breaking; regressions here would be hard to spot. PID/TID deduplication substitutes descending `uint32_t`-range values, which preserves uniqueness but may surprise downstream tools. Stats export now explicitly rejects multi-machine/multi-non-container-trace sessions. `DoWriteEvent` only copies simple JSON scalar types when filtering args, so richer unexpected event members would be skipped in the filtered path.
- Study notes: `ArgsBuilder` performs significant schema rewriting: flattens `debug`, extracts `legacy_trace_source_id`, rewrites `task.posted_from` to `src_*`, and normalizes `source` fields. `ExportSlices` is the densest logic: thread sync slices, async slices, global/process instant slices, legacy Chrome async IDs, virtual-track thread timing, and unsupported cases all branch there. `GetCounterValue` assumes `counter_table` is globally timestamp-sorted and avoids dataframe APIs for binary-size reasons.
