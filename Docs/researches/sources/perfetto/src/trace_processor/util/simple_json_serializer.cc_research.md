# Research: sources/perfetto/src/trace_processor/util/simple_json_serializer.cc

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/simple_json_serializer.cc`
- Purpose: callback-oriented facade over `JsonSerializer`, providing typed dict/array/value writers with nested lambdas instead of manual `OpenObject`/`Key`/`CloseObject` sequencing.
- Important symbols: `JsonDictSerializer`, `JsonArraySerializer`, and `JsonValueSerializer` are thin delegating wrappers; `SerializeJson` is the main entry point that creates the underlying `JsonSerializer`.
- Dependencies: `json_serializer.h`, standard functional/string primitives.
- Integration role: intended to simplify JSON emission in trace-processor utilities while reusing the existing low-level serializer’s escaping and numeric formatting behavior.
- Risks: the wrapper does not add structural validation beyond what `JsonSerializer` already does; all APIs take `std::function`, so heavy use may incur allocations/type-erasure overhead versus templates.
- Study notes: special floating-point handling is not implemented here explicitly; it comes from the underlying `JsonSerializer`, which the unit test relies on.
