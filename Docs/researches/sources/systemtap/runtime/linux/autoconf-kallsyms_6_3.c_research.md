# Research: sources/systemtap/runtime/linux/autoconf-kallsyms_6_3.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-kallsyms_6_3.c`
Purpose: detects the `module_kallsyms_on_each_symbol(const char *modname, fn, data)` prototype. Key symbols/deps: forward declaration against `<linux/module.h>`. Integration/risk/study: used by kprobe symbol-resolution compatibility logic; signature drift matters.
