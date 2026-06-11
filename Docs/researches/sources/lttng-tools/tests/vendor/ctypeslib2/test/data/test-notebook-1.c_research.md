# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-notebook-1.c

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-notebook-1.c`
Purpose: small variable-initializer fixture with scalar, string, and integer-array initializers. Not much structure, but it hits `VAR_DECL` and initializer extraction.

Study note: `int version = 2.0;` intentionally relies on C conversion rules, so generated Python should reflect the integer result after clang parsing.
