# Research: sources/systemtap/runtime/linux/autoconf-tracepoint-has-data.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-tracepoint-has-data.c`
Purpose: detects tracepoint registration APIs that accept callback data pointer, e.g. `register_trace_sched_process_fork(baz, NULL)`. Key symbols/deps: `<trace/events/sched.h>`, callback `baz(void *cb_data, ...)`. Integration/risk/study: tracepoint callback arity and data handling changed over time.
