# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/uses_heap.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/uses_heap.cpp`
**Purpose:** compile-time capability probe for `LTTNG_UST_ALLOCATE_COMPOUND_LITERAL_ON_HEAP`. **Key symbols:** return `0` if macro is defined, else `1`. **Deps/integration:** includes `<lttng/ust-compiler.h>` only; likely used by build/test logic as a feature detector. **Risks/study:** no runtime tracing here; interpretation is binary success/failure.
