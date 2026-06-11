# Research: sources/perfetto/src/trace_processor/types/variadic.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/types/variadic.h`
- Purpose: tagged union for trace argument values with more precision than SQLite’s native typing.
- Important symbols: `Variadic::Type`, factories `Integer/UnsignedInteger/String/Real/Pointer/Boolean/Json/Null`, `kTypeNames`, equality operator.
- Dependencies/integration: depends on `StringPool::Id`; used for args and JSON export paths where uint/pointer/json distinctions matter.
- Risks/study notes: manual tagged union means callers must respect `type`; equality for doubles uses `std::equal_to<double>()`, so exact bitwise-style comparison semantics apply.
