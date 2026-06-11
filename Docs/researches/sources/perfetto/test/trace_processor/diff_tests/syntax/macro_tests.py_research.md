# Research: sources/perfetto/test/trace_processor/diff_tests/syntax/macro_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/syntax/macro_tests.py`
Purpose: validates Perfetto macro definition, nesting, replacement, and token stringification. Important symbols are `CREATE PERFETTO MACRO ... RETURNS Expr/TableOrSubquery AS ...`, invocation syntax `foo!(...)`, and intrinsic `__intrinsic_stringify!`. Dependencies are only the SQL parser/expander on an empty trace. Integration role is parser/macro-expansion coverage, especially for nested macro evaluation and return-kind distinctions. Risks/study notes: `test_stringify` demonstrates token-preserving behavior rather than SQL evaluation, which is useful when reading macro metaprogramming code elsewhere.
