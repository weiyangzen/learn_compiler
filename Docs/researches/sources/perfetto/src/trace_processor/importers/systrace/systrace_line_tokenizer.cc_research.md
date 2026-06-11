# Research: sources/perfetto/src/trace_processor/importers/systrace/systrace_line_tokenizer.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_line_tokenizer.cc`
Purpose: regex-based tokenizer for one textual systrace line. It extracts task name, pid, optional tgid, CPU, timestamp, event name, and trailing args string.

Important symbols/configuration: constructor compiles a regex covering common systrace formats with optional TGID and IRQ-state fields; `Tokenize` uses prefix/suffix slicing around the regex match and converts the floating-point seconds timestamp to nanoseconds. Risks/study notes: the parser is intentionally tolerant but still regex-dependent, so malformed or unusual task names/formats may fail fast; timestamp conversion uses `double`, which can lose precision for very large values.
