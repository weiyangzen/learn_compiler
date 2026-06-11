# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a-provider.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a-provider.cpp`
**Purpose:** probe-generation unit for static-archive C++ tracepoints. **Key symbols:** `#define TRACEPOINT_CREATE_PROBES` and include of `tp-a.h`. **Deps/integration:** complements `tp-a-define.cpp`; this unit creates probe callsites/registration code. **Risks/study:** keep the DEFINE and CREATE_PROBES roles distinct when tracing symbol ownership.
