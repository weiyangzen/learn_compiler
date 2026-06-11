# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main_c-a.c

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main_c-a.c`
**Purpose:** C-only main for static-archive constructor/provider testing. **Key symbols:** `test_constructor_a`, `test_destructor_a`, and `tracepoint(tp, main)`. **Deps/integration:** uses `tp-a_c.h` and `tp.h`, omitting C++ object lifetime coverage. **Risks/study:** isolates plain C constructor/destructor semantics from C++ static initialization noise.
