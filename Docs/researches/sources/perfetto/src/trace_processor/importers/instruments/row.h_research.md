# Research: sources/perfetto/src/trace_processor/importers/instruments/row.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/instruments/row.h`
- Purpose: shared data model for parsed Instruments rows and cached XML entities.
- Important symbols: id typedefs, `kNullId`, `Binary`, `Frame`, `Process`, `Thread`, `Backtrace`, `alignas(8) Row`.
- Dependencies: `StringPool::Id`, `BuildId`, STL containers/strings.
- Integration role: in-memory interchange format between tokenizer, data tracker, and row parser.
- Risks: ids are plain `uint32_t` aliases, so type confusion is possible; `Row` leaves scalar members without default initialization except some ids.
