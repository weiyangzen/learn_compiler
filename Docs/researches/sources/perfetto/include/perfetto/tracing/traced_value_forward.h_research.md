# Research: sources/perfetto/include/perfetto/tracing/traced_value_forward.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/traced_value_forward.h`
- Purpose: lightweight forward declarations and trait scaffolding for traced-value/proto support checks.
- Important symbols: forward decls of `TracedValue`, `TracedArray`, `TracedDictionary`, `TracedProto`, `WriteIntoTracedValue`, `WriteIntoTracedProto`, `TraceFormatTraits`, `check_traced_value_support`, `check_traced_proto_support`.
- Dependencies/integration: included where only trait declarations are needed without pulling full traced-value machinery.
- Risks/study notes: purely compile-time plumbing; actual behavior lives in `traced_value.h` and `traced_proto.h`.
