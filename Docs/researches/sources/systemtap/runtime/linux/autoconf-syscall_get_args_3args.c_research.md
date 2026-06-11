# Research: sources/systemtap/runtime/linux/autoconf-syscall_get_args_3args.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-syscall_get_args_3args.c`
Purpose: detects the 3-argument `syscall_get_arguments(task, regs, args)` form. Key symbols/deps: `<asm/syscall.h>`, `<asm/ptrace.h>`. Integration/risk/study: syscall argument extraction API changed across kernels.
