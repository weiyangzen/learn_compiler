# Research: sources/systemtap/runtime/linux/autoconf-pr32194-uprobe-register-unregister.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-pr32194-uprobe-register-unregister.c`
Purpose: verifies presence of `uprobe_unregister_nosync` and `uprobe_unregister_sync`. Key symbols/deps: `<linux/uprobes.h>`, globals `c` and `d` referencing function addresses. Integration/risk/study: selects unregister semantics for uprobe teardown.
