# Research: sources/systemtap/runtime/linux/autoconf-mm-context-vdso-base.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-mm-context-vdso-base.c`
Purpose: probes for `tsk->mm->context.vdso_base`. Key symbols/deps: `<linux/sched.h>`, direct field access. Integration/risk/study: used when runtime needs VDSO address discovery; field names vary across architectures/kernels.
