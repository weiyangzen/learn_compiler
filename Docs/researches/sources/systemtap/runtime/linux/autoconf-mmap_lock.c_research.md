# Research: sources/systemtap/runtime/linux/autoconf-mmap_lock.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-mmap_lock.c`
Purpose: detects the `mmap_lock` API and helpers like `mmap_write_lock()` / `mmap_read_unlock()`. Key symbols/deps: `<linux/mm_types.h>`, `<linux/mmap_lock.h>`. Integration/risk/study: replaces older `mmap_sem` call sites in compatibility code.
