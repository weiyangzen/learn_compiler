# Research: sources/lttng-tools/src/common/testpoint/testpoint.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/testpoint/testpoint.hpp`
Defines two testpoint mechanisms. `TESTPOINT(label)` emits a guaranteed assembler label for debugger breakpoints; `testpoint(name)` is the dynamic wrapper mechanism gated by `lttng_testpoint_activated`, with `TESTPOINT_DECL(name)` generating a cached symbol lookup wrapper.
Important details are the caching fields `static int (*tp)(void)` and `static int found`, plus comments explaining why assembler labels are reliable even under inlining/optimization.
Integration role is testing/debugging infrastructure. Risks: macro-heavy API, dynamic testpoint signatures are fixed to `int(void)`, and wrapper state is per call site/function-static.
