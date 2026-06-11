# Research: sources/perfetto/src/trace_processor/importers/json/json_trace_parser.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/json/json_trace_parser.h`
- Purpose: declares parser API for JSON and embedded systrace lines.
- Important symbols: `ParseJsonPacket`, `ParseSystraceLine`, `MaybeAddFlow`, internal `json::Iterator it_`.
- Dependencies: parser types, string pool/storage, systrace line/parser, JSON parser.
- Integration role: sink-side counterpart to `JsonTraceTokenizer`.
- Risks: class comment understates current coverage; implementation handles far more than begin/end events, so comment is stale and could mislead maintainers.
