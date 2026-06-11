# Research: sources/systemtap/runtime/linux/autoconf-hw_breakpoint_context.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-hw_breakpoint_context.c`
Purpose: detects `register_wide_hw_breakpoint()` with added `void *context`. Key symbols/deps: `<linux/hw_breakpoint.h>`, wrapper `hw_breakpoint_context(...)`. Integration/risk/study: selects the perf/hw-breakpoint callback registration variant used by runtime probes.
