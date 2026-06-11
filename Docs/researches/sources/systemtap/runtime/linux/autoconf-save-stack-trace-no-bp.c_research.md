# Research: sources/systemtap/runtime/linux/autoconf-save-stack-trace-no-bp.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-save-stack-trace-no-bp.c`
Purpose: detects a `dump_trace()` signature variant without one parameter present in other kernels. Key symbols/deps: `save_stack_trace_tsk()`, `dump_trace(foo, 0, 0, &print_stack_ops, 0)`, `<asm/stacktrace.h>`. Integration/risk/study: stack unwinding callback signatures vary heavily by arch/kernel.
