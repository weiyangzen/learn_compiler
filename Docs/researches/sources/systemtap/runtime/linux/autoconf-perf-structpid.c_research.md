# Research: sources/systemtap/runtime/linux/autoconf-perf-structpid.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-perf-structpid.c`
Purpose: checks whether `perf_event_create_kernel_counter()` takes `struct task_struct *` rather than integer pid. Key symbols/deps: `<linux/perf_event.h>`, callback type `perf_overflow_handler_t`. Integration/risk/study: directly consumed by `perf.c` via `STAPCONF_PERF_STRUCTPID`.
