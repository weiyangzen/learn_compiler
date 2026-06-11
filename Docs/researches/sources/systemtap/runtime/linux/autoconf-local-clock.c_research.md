# Research: sources/systemtap/runtime/linux/autoconf-local-clock.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-local-clock.c`
Purpose: checks availability/declaration of `local_clock()`, including cases where `<linux/sched.h>` no longer brings it in transitively. Key symbols/deps: includes `<linux/blkdev.h>` as a header-workaround, then calls `local_clock()`. Integration/risk/study: indicates include-path and inline/export changes around sched clock code.
