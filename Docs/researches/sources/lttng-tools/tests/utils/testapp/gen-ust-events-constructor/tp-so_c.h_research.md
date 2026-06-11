# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-so_c.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-so_c.h`
**Purpose:** payload-free C tracepoint schema for shared-library constructor/destructor events. **Key symbols:** provider `tp_so_c` and two zero-argument events. **Deps/integration:** intended for C/C++ inclusion with `extern "C"` guards. **Risks/study:** the guard uses `_cplusplus` instead of `__cplusplus`, so C++ linkage protection will not activate as written; that is the most visible correctness risk in this header.
