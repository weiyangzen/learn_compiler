# Research: sources/lttng-tools/tests/utils/testapp/libbar.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/libbar.h`
**Purpose:** declaration header for `bar_function`. **Key symbols:** `int bar_function(void);`. **Deps/integration:** included by callers or test code, though the SDT binary uses `dlsym` with a cast instead. **Risks/study:** visible signature mismatch with `libbar.c`’s `void bar_function(void)` is an ABI/interface defect worth noting.
