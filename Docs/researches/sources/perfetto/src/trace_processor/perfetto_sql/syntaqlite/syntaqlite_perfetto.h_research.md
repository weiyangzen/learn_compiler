# Research: sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.h

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.h`
Generated amalgamated C API for Perfetto’s Syntaqlite dialect: compiler shims, cflag model, allocator/export config, core types, dialect loading, parser/tokenizer/incremental APIs, and Perfetto-specific AST/token declarations. Important ABI surfaces are `SyntaqliteCflags` fixed 3-byte layout, `SyntaqliteDialectTemplate`/`SyntaqliteDialect`, stable parser return codes, many parser-owned pointer lifetimes, and generated `SYNTAQLITE_TK_*`/`SyntaqliteNodeTag` values used elsewhere. Integration role is foundational: Perfetto’s tokenizer wrapper and any SQL parsing/macro/span tooling depend on these exact declarations; main risks are generated-layout drift, stale hardcoded token ids in C++ wrappers, and misuse of statement-relative vs expansion-layer offsets or parser-owned buffers.
