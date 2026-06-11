# Research: sources/lttng-ust/src/common/core.c

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/core.c`
Purpose: core transport/utility glue. It owns in-process lists of buffer/counter transports, register/unregister/find helpers, dummy context field handlers, `$app.` context-name detection, and allocation/free logic for channel buffer/counter wrapper objects. Dependencies include tracer/event structures and list primitives from the broader runtime. Risks: allocation/free paths are manual and type-switched; mismatched `chan->type` or partial initialization bugs would be fatal.
