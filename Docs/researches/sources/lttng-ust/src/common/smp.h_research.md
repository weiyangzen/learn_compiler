# Research: sources/lttng-ust/src/common/smp.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/smp.h`
- Purpose: declarations for CPU-topology helpers and a `for_each_possible_cpu` macro.
- Important symbols: `LTTNG_UST_CPUMASK_SIZE`, all `get_*cpu*` prototypes, and `for_each_possible_cpu(cpu)`.
- Dependencies/configuration: consumed by ringbuffer code and other per-CPU facilities.
- Integration role: central header for CPU-count discovery abstractions.
- Risks: macro iteration calls `get_possible_cpus_array_len()` in loop condition, so correctness depends on cached stability.
- Study notes: pairs directly with `smp.c`; the hidden visibility marks this as internal ABI only.
