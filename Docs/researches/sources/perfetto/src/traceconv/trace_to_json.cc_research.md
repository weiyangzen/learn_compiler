# Research: sources/perfetto/src/traceconv/trace_to_json.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_json.cc`
- Purpose: produces Chrome JSON trace output by combining userspace JSON export with ftrace/systrace-derived system trace data.
- Important flow: chooses `TraceWriter` vs `DeflateTraceWriter`, loads the trace with configurable sorting mode, calls `ExportUserspaceEvents` via SQL `export_json(...)` into a temp file, then appends `ExtractSystrace(..., wrapped_in_json=true, ...)`.
- Risk/study notes: userspace export is temp-file based rather than streamed; if export fails it falls back to an empty `traceEvents` array plus system trace data only.
