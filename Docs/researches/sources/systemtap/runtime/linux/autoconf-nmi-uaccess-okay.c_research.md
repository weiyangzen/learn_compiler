# Research: sources/systemtap/runtime/linux/autoconf-nmi-uaccess-okay.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-nmi-uaccess-okay.c`
Purpose: detects non-inline `nmi_uaccess_okay()`. Key symbols/deps: `<linux/mm.h>`, `<asm/tlbflush.h>`, `bool foo(void)`. Integration/risk/study: used when probes need to guard user-memory access from NMI context.
