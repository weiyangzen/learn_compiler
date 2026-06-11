# Research: sources/systemtap/runtime/linux/autoconf-utrace-via-tracepoints2.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-utrace-via-tracepoints2.c`
Purpose: same as previous, but for kernels where `sched_process_exit` gained `bool group_dead`. Key symbols/deps: altered callback signature for `__sched_process_exit`. Integration/risk/study: one more branch in tracepoint ABI compatibility.
