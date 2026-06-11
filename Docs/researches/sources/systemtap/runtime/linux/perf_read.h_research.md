# Research: sources/systemtap/runtime/linux/perf_read.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/perf_read.h`
Purpose: provides `_stp_perf_read_init` / `_stp_perf_read` declarations or inert stubs depending on `_HAVE_PERF_`. Key symbols/deps: conditional compilation only. Integration/risk/study: lets code reference perf-read entry points even when perf support is omitted.
