# Research: sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/sqlite_tokenizer.h

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/sqlite_tokenizer.h`
Public C++ tokenizer facade that hides the large generated header by forward-declaring `SyntaqliteTokenizer` and re-exporting selected token ids as `sql_token::k*` constants. Key API pieces are `Token`, `IsTerminal`, `Next*` methods, substring/rewrite helpers, and explicit non-copyable/non-movable semantics around an opaque tokenizer handle. Integration role is to give Perfetto SQL code a small tokenizer contract; risk is the hardcoded token-number ABI that must stay synchronized with generated Syntaqlite output.
