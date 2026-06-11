# Research: sources/perfetto/test/trace_processor/diff_tests/syntax/stdlib_docs_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/syntax/stdlib_docs_tests.py`
Purpose: tests stdlib introspection/documentation intrinsics. Important symbols are `__intrinsic_stdlib_modules()`, `__intrinsic_stdlib_tables(module)`, `__intrinsic_stdlib_functions(module)`, `__intrinsic_stdlib_macros(module)`, JSON column metadata via `json_each`, and fields like `package`, `description`, `args`, `return_description`, and `exposed`. Dependencies are the stdlib metadata registry and JSON support, all exercised on empty traces. Integration role is to keep self-documentation APIs stable for tooling, docs generation, and UI discovery. Risks/study notes: null-module tests establish that these intrinsics fail soft by returning zero rows, not errors.
