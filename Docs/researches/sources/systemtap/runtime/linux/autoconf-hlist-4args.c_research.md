# Research: sources/systemtap/runtime/linux/autoconf-hlist-4args.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-hlist-4args.c`
Purpose: detects the 4-argument `hlist_for_each_entry()` macro form. Key symbols/deps: `<linux/list.h>`, `struct foo`, `hlist_for_each_entry(fooptr, n, h, foo_a)`. Integration/risk/study: used to adapt list iteration wrappers/macros; macro shape matters more than symbol export.
