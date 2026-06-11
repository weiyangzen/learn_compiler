# Research: sources/systemtap/runtime/linux/autoconf-proc_ops.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-proc_ops.c`
Purpose: detects `struct proc_ops` and `.proc_open`, introduced when procfs stopped using `struct file_operations`. Key symbols/deps: `<linux/proc_fs.h>`, static `proc_ops_test`. Integration/risk/study: compile-time switch for procfs callback tables.
