# Research: sources/systemtap/runtime/linux/autoconf-get_user_pages-notask_struct.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-get_user_pages-notask_struct.c`
Purpose: detects the Linux 5.9-era `get_user_pages()` form with no `task_struct *` parameter. Key symbols/deps: `gupr_wrapper(struct mm_struct *mm, ...)` in `<linux/mm.h>`. Integration/risk/study: drives conditional code for post-5.9 GUP APIs; study together with the earlier `...-flags.c` probe because both dimensions matter.
