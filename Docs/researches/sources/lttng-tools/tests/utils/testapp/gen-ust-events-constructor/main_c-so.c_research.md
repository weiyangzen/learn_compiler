# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main_c-so.c

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main_c-so.c`
**Purpose:** C-only main for shared-library constructor/provider testing. **Key symbols:** `test_constructor_so`, `test_destructor_so`, and `tracepoint(tp, main)`. **Deps/integration:** uses `tp-so_c.h` plus base `tp.h`; it is the C analogue of the shared-library C++ test. **Risks/study:** useful for separating shared-provider effects from C++ object construction.
