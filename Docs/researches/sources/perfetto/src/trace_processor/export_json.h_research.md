# Research: sources/perfetto/src/trace_processor/export_json.h

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/export_json.h`
- Purpose: internal header declaring JSON export entry points from `TraceStorage`.
- Important symbols: `ExportJson(const TraceStorage*, FILE*)` and test-focused overload taking `OutputWriter*` plus optional argument/metadata/label filters.
- Dependencies: internal storage header plus public export API types from `perfetto/ext/trace_processor/export_json.h`.
- Integration role: thin internal bridge between trace-processor internals and externally declared `OutputWriter`/predicate interfaces.
- Risks: minimal; behavior is entirely in `export_json.cc`.
- Study notes: comment explicitly marks the `OutputWriter*` overload as “For testing”, but production code in the `.cc` also uses it as the core implementation.
