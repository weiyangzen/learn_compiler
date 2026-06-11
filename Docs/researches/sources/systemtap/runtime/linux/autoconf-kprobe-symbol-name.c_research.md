# Research: sources/systemtap/runtime/linux/autoconf-kprobe-symbol-name.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-kprobe-symbol-name.c`
Purpose: verifies `struct kprobe` has a writable `symbol_name` member. Key symbols/deps: `<linux/kprobes.h>`, `kp->symbol_name = "dummy";`. Integration/risk/study: needed for symbol-based kprobe registration in `kprobes.c`.
