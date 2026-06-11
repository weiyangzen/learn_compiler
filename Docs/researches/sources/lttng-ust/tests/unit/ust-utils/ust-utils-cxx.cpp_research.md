# Research: sources/lttng-ust/tests/unit/ust-utils/ust-utils-cxx.cpp

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/unit/ust-utils/ust-utils-cxx.cpp`
Purpose: C++ wrapper that includes the shared `ust-utils` test body. Important symbols: includes `<lttng/ust-utils.h>` and then `extern "C"` wraps `ust-utils-common.h`; deps: C++ build. Integration role: verifies the public macros are C++-compatible with the same behavioral assertions as C.
