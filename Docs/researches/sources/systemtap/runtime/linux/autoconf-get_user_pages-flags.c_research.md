# Research: sources/systemtap/runtime/linux/autoconf-get_user_pages-flags.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-get_user_pages-flags.c`
Purpose: compile-time probe for the `get_user_pages()` signature variant that uses `unsigned int gup_flags` instead of `write/force`. Key symbols/deps: `gupr_wrapper()`, `<linux/mm.h>`, direct call to `get_user_pages(tsk, mm, start, nr_pages, gup_flags, pages, vmas)`. Integration/risk/study: used to select the correct SystemTap compatibility path for 4.4-era kernels; it only proves header-level callability, not export/runtime availability.
