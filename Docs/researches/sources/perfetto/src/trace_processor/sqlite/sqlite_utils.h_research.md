# Research: sources/perfetto/src/trace_processor/sqlite/sqlite_utils.h

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/sqlite_utils.h`
- Purpose: declares macros and inline helpers for SQLite vtab/function implementations plus the utilities implemented in `sqlite_utils.cc`.
- Important symbols/configuration: `SQLITE_RETURN_IF_ERROR`, `SQLITE_ASSIGN_OR_RETURN`, `MovePointer<T>`, `kSqliteStatic`, `kSqliteTransient`, `SqliteValueToSqlValue`, `SqlValueToString`, `SetError` overloads, `ReturnNullFromFunction`, `ReturnVoidFromFunction`, `ValidateFunctionArguments`, `SqlValueTypeToSqliteTypeName`, and templated `ExtractArgument`/`InvalidArgumentTypeError`.
- Dependencies: SQLite, Perfetto status/logging/macros, `SqlValue`, and `sqlite_result` bindings.
- Integration role: header-only convenience layer for implementing safe, consistent SQLite extension code throughout trace processor.
- Risks: `SqliteValueToSqlValue` has no explicit `SQLITE_NULL` case, so callers must understand default `SqlValue` null semantics from `basic_types.h`. `ValidateFunctionArguments` assumes equality-only constraints for argument columns and mutates `sqlite3_index_info` in place.
- Study notes: `MovePointer` exists specifically because SQLite owns pointer-passing lifetimes, so move-only state must be wrapped to survive API boundaries.
