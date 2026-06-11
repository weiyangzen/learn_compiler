# Research: sources/lttng-ust/src/common/counter/counter-api.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter/counter-api.h`
Purpose: inline arithmetic core for counter updates. It implements `lttng_counter_add/inc/dec` atop `__lttng_counter_add`, using atomic CAS loops, optional per-CPU to per-channel “global sum step” rebalancing, and overflow/underflow bitmap tracking. Integration role is hot-path counter mutation logic shared by transports. Risks: correctness depends on index validation, CPU lookup, atomic width support macros, and intentional modular unsigned arithmetic when operating on signed storage.
