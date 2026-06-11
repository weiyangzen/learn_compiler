# Research: sources/lttng-ust/src/common/counter/counter-config.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter/counter-config.h`
Purpose: declarative config types for counter allocation, synchronization, arithmetic mode, and element size. `struct lib_counter_config` is the central knob set consumed by both transport implementations and generic counter code. Integration role is stable configuration plumbing across the counter subsystem. Study note: saturating arithmetic is declared but not implemented yet.
