# Research: sources/perfetto/src/trace_processor/importers/instruments/instruments_xml_tokenizer.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/instruments/instruments_xml_tokenizer.cc`
- Purpose: streaming XML tokenizer for `xctrace export ... --xpath` output, extracting signpost-based clock sync rows and CPU sample rows.
- Important symbols: `Impl` state machine around Expat callbacks, element/ref caching maps, `RowDataTracker data_`, `stream_` to `RowParser`, `ToTraceTimestamp`, `GetOrInsertByRef`.
- Dependencies: Expat, `ClockTracker`, `RowDataTracker`, `RowParser`, `TraceSorter`, `BuildId`, storage/context.
- Integration role: importer front-end for Instruments XML; converts repeated XML `id/ref` structure into deduplicated row/backtrace/frame/binary objects and clock snapshots.
- Risks: parser assumes `id` or `ref` is the first XML attribute and uses `PERFETTO_DCHECK`; malformed but syntactically valid exports could misparse in release if this invariant breaks. Multiple `CharacterData` callbacks per element are not accumulated, so split text nodes would overwrite/partially parse values. Caches use raw pointers into `std::map` values, forcing pointer-stability constraints.
- Study notes: rows with `backtrace` are treated as samples; rows without `backtrace` but with subsystem `dev.perfetto.clock_sync` create file-clock to boottime snapshots.
