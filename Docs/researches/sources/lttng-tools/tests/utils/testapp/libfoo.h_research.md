# Research: sources/lttng-tools/tests/utils/testapp/libfoo.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/libfoo.h`
**Purpose:** header for `foo_function` and `overridable_function`. **Key symbols:** declares `int foo_function(void);` and `void overridable_function(void);`. **Deps/integration:** consumed by the SDT test binary. **Risks/study:** `foo_function`’s declared return type conflicts with `libfoo.c`’s `void foo_function(void)`.
