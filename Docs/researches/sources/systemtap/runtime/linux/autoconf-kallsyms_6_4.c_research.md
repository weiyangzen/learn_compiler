# Research: sources/systemtap/runtime/linux/autoconf-kallsyms_6_4.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-kallsyms_6_4.c`
Purpose: detects the `kallsyms_on_each_symbol(fn, data)` form without module argument. Key symbols/deps: `<linux/kallsyms.h>`. Integration/risk/study: pairs with `..._6_3.c` to choose correct callback wrappers in `kprobes.c`.
