# Research: sources/systemtap/runtime/linux/autoconf-udelay_simple.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-udelay_simple.c`
Purpose: detects `udelay_simple()`. Key symbols/deps: `<asm/delay.h>`, `foo(unsigned long long usecs)`. Integration/risk/study: session init may later resolve/export this symbol dynamically if not exported.
