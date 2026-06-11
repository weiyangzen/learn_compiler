# Research: sources/systemtap/runtime/linux/autoconf-real-parent.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-real-parent.c`
Purpose: checks for `task_struct.real_parent`. Key symbols/deps: `<linux/sched.h>`, assigns `p = t.real_parent`. Integration/risk/study: task ancestry field names changed in some patched kernels.
