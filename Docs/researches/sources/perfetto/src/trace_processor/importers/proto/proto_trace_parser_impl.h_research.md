# Research: sources/perfetto/src/trace_processor/importers/proto/proto_trace_parser_impl.h

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_parser_impl.h`
- Purpose: declares the concrete parser entrypoints used by the sorter to emit parsed events.
- Key symbols: `ParseTracePacket`, `ParseTrackEvent`, `ParseEtwEvent`, `ParseFtraceEvent`, `ParseInlineSchedSwitch`, `ParseInlineSchedWaking`; private Chrome/metatrace helpers; cached interned string ids and `metatrace_interned_strings_`.
- Dependencies/integration: couples global parse context with module context; stores interned ids for raw Chrome event names and a fallback missing-metatrace string.
- Risks/study notes: small header, but it reveals the parser’s split between module dispatch and hardcoded packet families.
