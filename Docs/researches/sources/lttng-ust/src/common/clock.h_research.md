# Research: sources/lttng-ust/src/common/clock.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/clock.h`
Purpose: trace clock abstraction. It declares `struct lttng_ust_trace_clock`, external global `lttng_ust_trace_clock`, and inline readers that fall back to `CLOCK_MONOTONIC` if no custom clock is installed. Integration role is timestamp sourcing across the tracing runtime. Risk: readers rely on shared-pointer publication and dependency barriers, so initialization ordering matters.
