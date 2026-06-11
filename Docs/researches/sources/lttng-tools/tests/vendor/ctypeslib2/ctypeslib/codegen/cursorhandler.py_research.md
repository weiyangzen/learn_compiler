# Research: sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/cursorhandler.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/cursorhandler.py`
Purpose: concrete `ClangHandler` for AST `CursorKind` nodes, turning declarations/expressions/macros into `typedesc` IR objects consumed later by codegen. Important entrypoints are `parse_cursor()`, declaration handlers like `FUNCTION_DECL`, `TYPEDEF_DECL`, `VAR_DECL`, `STRUCT_DECL`/`UNION_DECL`, and macro/literal helpers such as `_literal_handling()` and `MACRO_DEFINITION()`.

Dependencies and integration: tightly coupled to `clang.cindex` cursor/type/token APIs, `typedesc` model classes, and registry helpers inherited from `handler.py`. The file is the main bridge from libclang cursors to ctypeslib’s internal type graph, including record layout repair via `_fixup_record()`, padding synthesis via `_make_padding()`, and bitfield normalization via `_fixup_record_bitfields_type()`.

Risks/study notes: many `FIXME`/bug-workaround paths reflect libclang instability, especially for unexposed types, anonymous fields, token extents, integer literal evaluation, raw strings, macros, and incomplete/flexible arrays. `VAR_DECL()` registers a `typedesc.Variable` but returns `True`, so downstream behavior must rely on registry side effects rather than return values.
