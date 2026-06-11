# Research: sources/systemtap/runtime/linux/autoconf-stacktrace_ops-int-address.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-stacktrace_ops-int-address.c`
Purpose: detects `stacktrace_ops.address` callback returning `int` and accepting `reliable`. Key symbols/deps: `<asm/stacktrace.h>`, `struct stacktrace_ops ops = {.address=print_stack_address}`. Integration/risk/study: callback prototype drift directly affects compileability of unwind helpers.
