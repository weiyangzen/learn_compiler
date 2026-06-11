# Research: sources/perfetto/src/trace_processor/util/sql_argument.h

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/sql_argument.h`
- Purpose: declares SQL argument type system and parsed argument representation for trace-processor SQL features.
- Important symbols: `enum class Type` includes richer logical types than raw `SqlValue::Type`, notably `kBool` and `kAny`; `ArgumentDefinition` stores `$name`, logical `Type`, and optional variadic flag with helpers for `dollar_name()` and `name()`.
- Dependencies: `NullTermStringView`, Perfetto status/logging/basic types, and standard string/vector/optional types.
- Integration role: shared contract for SQL function registration/parsing layers that need typed argument metadata and stable string serialization.
- Risks: variadic semantics are documented but not enforced in this header/parser pair; callers creating `ArgumentDefinition` directly can violate prototype rules unless validated elsewhere.
- Study notes: `name()` returns a view excluding the leading `$`, so both internal and SQL-surface forms are available without extra allocations.
