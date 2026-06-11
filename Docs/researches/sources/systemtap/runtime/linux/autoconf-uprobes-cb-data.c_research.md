# Research: sources/systemtap/runtime/linux/autoconf-uprobes-cb-data.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-uprobes-cb-data.c`
Purpose: detects `uprobe_consumer.handler` signature with trailing `__u64 *data`. Key symbols/deps: guarded by uprobes config, assigns `uc.handler = handler`. Integration/risk/study: uprobe callback ABI compatibility.
