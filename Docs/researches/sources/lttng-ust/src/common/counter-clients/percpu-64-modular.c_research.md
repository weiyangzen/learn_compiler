# Research: sources/lttng-ust/src/common/counter-clients/percpu-64-modular.c

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter-clients/percpu-64-modular.c`
Purpose: same transport pattern as the 32-bit file, but with `COUNTER_SIZE_64_BIT`. Important symbols and integration role are identical except for wider counters and backend name `"counter-per-cpu-64-modular"`. Risk/study note: behavior parity with the 32-bit version means maintenance drift between the two files is a likely review target.
