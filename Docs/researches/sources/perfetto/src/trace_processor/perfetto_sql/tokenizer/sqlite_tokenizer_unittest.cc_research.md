# Research: sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/sqlite_tokenizer_unittest.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/sqlite_tokenizer_unittest.cc`
Covers basic tokenizer behavior: empty input, whitespace-only input, semicolon parsing, a simple `SELECT * FROM slice;`, and end-of-input traceback behavior. Important test pattern is `Tokenize` looping until `t.str.empty()`, matching the implementation’s EOF sentinel contract rather than a dedicated EOF type. Coverage is intentionally narrow; gaps include comments, variables, non-ASCII, malformed SQL, and rewrite/substr helper behavior.
