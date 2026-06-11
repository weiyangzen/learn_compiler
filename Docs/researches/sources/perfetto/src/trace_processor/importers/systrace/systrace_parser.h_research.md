# Research: sources/perfetto/src/trace_processor/importers/systrace/systrace_parser.h

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_parser.h`
Purpose: declares the systrace parser and inlines the wire-format parser for individual `B|tgid|name`-style trace marker strings.

Important symbols/configuration: `systrace_utils::SystraceParseResult`, `SystraceTracePoint`, factory helpers `B/E/C/S/F/I/N/G/H`, and inline `ParseSystraceTracePoint`; `SystraceParser::GetOrCreate` stores the parser inside `TraceProcessorContext`.

Dependencies/integration: uses `base::StringView`, string conversion helpers, `TraceProcessorContext`, and `TraceStorage` string IDs; parser output feeds `systrace_parser.cc`.

Risks: inline parser accepts some permissive variants, notably bare `E` and two `H` forms; unsupported `trace_event_clock_sync:` is deliberately ignored rather than treated as failure.

Study notes: the header contains the actual textual grammar for systrace markers, so it is the best entry point for understanding accepted event forms.
