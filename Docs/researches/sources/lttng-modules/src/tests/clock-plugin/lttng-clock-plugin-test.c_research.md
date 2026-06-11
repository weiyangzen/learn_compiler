# Research: sources/lttng-modules/src/tests/clock-plugin/lttng-clock-plugin-test.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/tests/clock-plugin/lttng-clock-plugin-test.c`
Regression-test clock plugin providing deterministic time behavior.

Important symbols:
Implements `struct lttng_trace_clock ltc` with `read64=0`, `freq=1000`, fixed UUID/name/description.
`lttng_clock_plugin_init()` registers it with `lttng_clock_register_plugin()` at `fs_initcall` time.
`module_exit` unregisters it.

Dependencies and integration:
Uses the LTTng clock plugin ABI from `lttng/clock.h`. Freezing time makes metadata clock offsets and event timestamps deterministic for tests.

Risks/study notes:
Because `read64()` always returns 0, any code assuming monotonic timestamp progress will behave differently under tests.
