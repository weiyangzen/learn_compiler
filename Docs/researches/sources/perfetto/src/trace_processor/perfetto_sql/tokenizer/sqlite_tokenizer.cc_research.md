# Research: sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/sqlite_tokenizer.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/sqlite_tokenizer.cc`
Implements `SqliteTokenizer` as a thin RAII wrapper over `syntaqlite_tokenizer_create_with_dialect(..., syntaqlite_perfetto_dialect())`, plus substring/traceback/rewrite helpers over `SqlSource`. Important symbols are the static_asserts binding local `sql_token::k*` constants to generated `SYNTAQLITE_TK_*`, `Next()` returning an end sentinel as `{empty, kIllegal}`, and pointer-arithmetic-based `Substr`/`Rewrite` methods. Main risks are token-id drift, invalid token/string_view use after `Reset`, and reliance on all tokens originating from the current `SqlSource` buffer.
