# Research: sources/perfetto/src/trace_processor/sqlite/sqlite_utils_unittest.cc

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/sqlite_utils_unittest.cc`
- Purpose: unit-tests schema extraction from SQLite tables.
- Important symbols: `GetColumnsForTableTest` fixture, in-memory SQLite setup, `PrepareValidStatement`, `RunStatement`, and tests for valid input, unknown column type, and unknown table name.
- Dependencies: raw SQLite API, `ScopedDb/ScopedStmt`, `sqlite::utils::GetColumnsForTable`, and status matchers.
- Integration role: regression coverage for the utility most likely to encounter real schema drift or malformed input.
- Risks covered: ensures unsupported types and absent tables fail with errors instead of crashing.
- Study notes: tests are intentionally narrow; they do not cover table-valued-function name stripping beyond the implementation path in `GetColumnsForTable`.
