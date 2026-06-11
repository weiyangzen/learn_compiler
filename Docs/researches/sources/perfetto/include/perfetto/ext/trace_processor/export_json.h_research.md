# Research: sources/perfetto/include/perfetto/ext/trace_processor/export_json.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/trace_processor/export_json.h`
Public JSON export surface around `TraceProcessorStorage`. Important symbols are filter predicates for arguments/metadata/labels, abstract `json::OutputWriter`, and `ExportJson(...) -> base::Status`. Integration role is exporter customization for Chrome/embedders; risks are callback complexity, out-parameter predicate (`ArgumentNameFilterPredicate*`), and output streaming behavior being status-based rather than exception-based.
