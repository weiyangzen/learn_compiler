# Research: sources/lttng-ust/src/lib/lttng-ust/futex.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/futex.c`
Portable futex compatibility implementation used when native futex support is absent or unsuitable. It provides a condition-variable based non-async path and a polling-based async-signal-safe path, both serialized with explicit memory barriers; risk/study note: the async fallback busy-waits with `poll(..., 10)`, so it trades correctness and signal safety for latency/CPU efficiency.
