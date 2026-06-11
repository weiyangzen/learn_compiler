# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a-define.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a-define.cpp`
**Purpose:** one-definition unit for static-archive C++ provider metadata. **Key symbols:** `#define TRACEPOINT_DEFINE` before including `tp-a.h`. **Deps/integration:** must be linked with matching provider/probe units so the `tp_a` tracepoints are materialized exactly once. **Risks/study:** classic LTTng split-define/probe pattern; duplicate define units would be problematic.
