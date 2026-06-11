# Research: sources/systemtap/runtime/linux/autoconf-procfs-owner.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-procfs-owner.c`
Purpose: checks whether `struct proc_dir_entry` still has `.owner`. Key symbols/deps: `<linux/proc_fs.h>`, stack `struct proc_dir_entry foo; foo.owner = ...`. Integration/risk/study: older procfs ownership field probe.
