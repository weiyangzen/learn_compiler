# Research: sources/systemtap/runtime/linux/autoconf-inode-uretprobes.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-inode-uretprobes.c`
Purpose: checks whether uretprobes are supported in the inode/uprobes API. Key symbols/deps: guarded by `CONFIG_ARCH_SUPPORTS_UPROBES` and `CONFIG_UPROBES`; `struct uprobe_consumer uc = { .ret_handler = NULL }`. Integration/risk/study: compile failure deliberately signals unavailable uretprobe support.
