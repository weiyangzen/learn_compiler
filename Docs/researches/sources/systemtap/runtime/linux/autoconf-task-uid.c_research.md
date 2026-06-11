# Research: sources/systemtap/runtime/linux/autoconf-task-uid.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-task-uid.c`
Purpose: checks direct `task_struct.uid` access. Key symbols/deps: `<linux/sched.h>`, assigns `foo->uid = 0`. Integration/risk/study: older task credential layout probe; newer kernels use `cred` helpers instead.
