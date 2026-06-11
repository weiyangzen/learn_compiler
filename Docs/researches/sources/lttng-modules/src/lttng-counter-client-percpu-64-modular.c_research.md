# Research: sources/lttng-modules/src/lttng-counter-client-percpu-64-modular.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-counter-client-percpu-64-modular.c`
- Purpose: same transport pattern as the 32-bit file, but with per-CPU 64-bit modular counters.
- Important symbols: identical API surface, with `client_config.counter_size = COUNTER_SIZE_64_BIT` and transport name `"counter-per-cpu-64-modular"`.
- Dependencies/integration: same lib-counter and channel-counter glue.
- Risks/study notes: module description string still says `"32-bit overflow client"`, which looks like a copy/paste metadata bug rather than functional logic.
