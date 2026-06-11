# Research: sources/perfetto/src/trace_processor/importers/common/v8_profile_parser.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/common/v8_profile_parser.h`
Purpose: typed representation of parsed V8 CPU profiles. `V8CallFrame`, `V8Node`, and `V8Profile` capture URLs, function names, parent/children links, samples, and time deltas.
Integration: header is data-model only, with two entry points for plain-profile JSON and trace-event-args JSON. Risks/study notes: structure is deliberately minimal; no validation helpers exist for node/sample consistency or required-field completeness.
