# Research: sources/perfetto/src/trace_processor/plugins/core_functions/window_functions.h

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/core_functions/window_functions.h`
Implements `LastNonNullAggregateContext` and `LastNonNull` SQLite window function. Key behavior: `PushBack` duplicates the latest non-null `sqlite3_value`, `PopFront` tracks window shrinkage by index, `Value` emits the current cached value, and `Final` returns it then frees owned state; static_asserts require trivial/standard-layout storage because SQLite allocates the context with raw memory semantics. Main risks are manual lifetime management around `sqlite3_value_dup/free`, correctness depending on window callbacks arriving in expected order, and no copy/move protections because the context is raw-memory managed.
