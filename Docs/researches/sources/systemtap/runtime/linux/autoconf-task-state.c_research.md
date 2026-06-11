# Research: sources/systemtap/runtime/linux/autoconf-task-state.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-task-state.c`
Purpose: probes the pre-rename `task_struct.state` field. Key symbols/deps: `<linux/sched.h>`, assigns `foo->state = 0`. Integration/risk/study: post-2021 kernels renamed/shrank this field; runtime must switch accordingly.
