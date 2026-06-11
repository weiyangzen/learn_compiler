# Research: sources/perfetto/src/trace_processor/perfetto_sql/parser/perfetto_sql_parser_unittest.cc

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/perfetto_sql_parser_unittest.cc`
Purpose: behavioral spec for parser coverage across plain SQL, Perfetto DDL, includes, macros, delegate functions, variadics, and source rewrite tracking. Important symbols: fixture helpers `Parse`, `RegisterMacro`, `ParseOne`; tests assert exact `Statement` payloads and `statement_sql()`/`original_sql()` rewrite behavior. Deps: parser header, `perfetto_sql_test_utils.h`, `FunctionPrototype`, `SqlSource`, `sql_argument`, gTest/gMock; integration role is regression coverage for parser grammar and macro expander/source-lineage machinery. Risks/study notes: tests reveal key invariants not obvious in the header, especially `DELEGATES TO`, variadic restrictions, case-insensitive keywords, intrinsic macros, and that macro expansion must preserve authored traceback positions; equality helpers intentionally ignore some struct fields, so unit assertions may not fully pin all parser state.
