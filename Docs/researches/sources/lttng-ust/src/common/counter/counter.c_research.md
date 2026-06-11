# Research: sources/lttng-ust/src/common/counter/counter.c

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter/counter.c`
Purpose: non-inline lifecycle and read/aggregate/clear logic for counters. It computes strides, validates creation arguments, builds per-channel/per-CPU shared-memory layouts, tracks whether all expected SHM objects have arrived, and implements typed load/aggregate/reset operations with overflow propagation. Integration role is the main implementation behind the counter API and transports. Risks: SHM layout sizing is ABI-relevant, daemon vs. non-daemon creation paths diverge, and CPU-count assumptions come from the platform helper layer.
