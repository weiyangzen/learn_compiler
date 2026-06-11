# Research: sources/perfetto/src/trace_processor/perfetto_sql/parser/perfetto_sql_test_utils.h

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/perfetto_sql_test_utils.h`
Purpose: test-only comparators/printers for parser objects and `SqlSource` substring extraction. Important symbols: overloaded `operator==` for parser payloads and `StatusOr`, stream printers for `SqlSource`, `FunctionPrototype`, `Statement`, and `FindSubstr`. Deps: parser header, `FunctionPrototype`, `SqlSource`, `sql_argument`, gTest; integration role is enabling readable assertions in parser tests without polluting production code. Risks/study notes: equality operators are intentionally partial in places (`CreateFunction` ignores `target_function`, `CreateTable` ignores schema/replace, `CreateView` ignores schema/replace), so tests relying on `ASSERT_EQ` may miss regressions unless they inspect fields directly as some intrinsic tests do.
