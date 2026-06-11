# Research: sources/perfetto/src/trace_processor/util/owned_sql_value.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/owned_sql_value.h`
Purpose: provides an owning deep-copy wrapper around non-owning `SqlValue` so SQL values can outlive SQLite callback argument buffers. Important symbols are `OwnedSqlValue::Data`, converting constructor from `SqlValue`, typed accessors, `type()`, and `AsSqlValue()` which returns a non-owning view backed by owned storage. Dependencies are `basic_types.h`, `variant`, and Perfetto variant helpers; integration role is safe retention of string/blob SQL values across asynchronous or delayed use. Risks/study notes: accessors assume correct active type and use `unchecked_get`, and `AsSqlValue()` pointers become invalid after move/reassignment/destruction.
