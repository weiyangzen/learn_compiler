# Research: sources/systemtap/runtime/linux/autoconf-old-inode-uprobes.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-old-inode-uprobes.c`
Purpose: detects the old inode-uprobes API using `register_uprobe` / `unregister_uprobe`. Key symbols/deps: guarded by uprobes config, stores function addresses in globals. Integration/risk/study: distinguishes pre-`uprobe_register` API kernels.
