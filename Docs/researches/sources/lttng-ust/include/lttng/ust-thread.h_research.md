# Research: sources/lttng-ust/include/lttng/ust-thread.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-thread.h`
Purpose: explicit per-thread initialization API. The sole symbol `lttng_ust_init_thread()` is documented as usually unnecessary because initialization is lazy, but needed before signal handlers nesting over new threads use tracepoints. Integration role is signal-safety preparation for thread-local tracer state; risk is missing eager init in signal-heavy environments.
