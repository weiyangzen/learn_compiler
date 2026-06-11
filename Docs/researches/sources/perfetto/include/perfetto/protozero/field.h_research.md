# Research: sources/perfetto/include/perfetto/protozero/field.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/protozero/field.h`
Perf-sensitive decoded protobuf field representation. It stores field id/type plus either an integer value or a pointer-sized payload address, and provides typed accessors, `get(...)` helpers, and reserialization methods; the `static_assert(sizeof(Field) == 16)` shows layout is performance-tuned. Risks are lifetime of length-delimited data being external, and type validation mostly happening only in DCHECK builds.
