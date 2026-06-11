# Research: sources/perfetto/src/trace_processor/plugins/to_ftrace/to_ftrace.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/to_ftrace/to_ftrace.cc`
Purpose: implements `TO_FTRACE(id)` by serializing a row of `ftrace_event_table` back into textual ftrace format, including event-specific argument formatting. Important symbols: `FtraceTime`, `ArgsSerializer` and its many event handlers, `SystraceSerializer`, `ToFtrace::Step`, and `ToFtracePlugin`. Dependencies include `TraceStorage`, arg table cursors, event descriptors, many ftrace proto field constants, `SystemInfoTracker`, flag decoders, and `DynamicStringWriter`. Integration role: reverse-projection/debug/export facility for ftrace events, probably used by analysis and developer tooling. Risks: highly manual event-name dispatch can drift from descriptors or kernel formatting; unsupported `chrome_event.*`/`track_event.*` rows return null-ish `ScopedCString(nullptr)` and become errors in `ToFtrace`; field-id caching assumes stable descriptors and contiguous arg-set rows. Study notes: serializer falls back to generic `key=value` output when no special handler exists; prefix formatting reconstructs task name/tid/tgid/cpu/timestamp similar to kernel trace lines.
