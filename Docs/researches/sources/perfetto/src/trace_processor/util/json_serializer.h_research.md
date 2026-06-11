# Research: sources/perfetto/src/trace_processor/util/json_serializer.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/json_serializer.h`
Purpose: low-level stateful JSON writer with optional pretty-printing, direct escaping, and nesting/comma management. Important API is `JsonSerializer` with `OpenObject/OpenArray`, `CloseObject/CloseArray`, `Key`, typed value writers, `ToString`, `GetStringView`, and `Clear`; internals track `ScopeContext`, emptiness, and `AppendEscapedString`. Integration role: efficient JSON emission without needing a DOM or callback framework. Risks/study notes: API relies on caller discipline for object-vs-array sequencing, special floats serialize as strings (`"NaN"`, `"Infinity"`), and UTF-8 decoding in `AppendEscapedString` is compact but not heavily validated against malformed byte sequences.
