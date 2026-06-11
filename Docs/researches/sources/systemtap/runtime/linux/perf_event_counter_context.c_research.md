# Research: sources/systemtap/runtime/linux/perf_event_counter_context.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/perf_event_counter_context.c`
Purpose: detects `perf_event_create_kernel_counter(..., callback, context)` with trailing context pointer. Key symbols/deps: wrapper `pref_ec_context(...)`. Integration/risk/study: autoconf result influences the call form used in `perf.c`.
