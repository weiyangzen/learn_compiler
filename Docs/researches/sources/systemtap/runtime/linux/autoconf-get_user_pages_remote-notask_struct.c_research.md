# Research: sources/systemtap/runtime/linux/autoconf-get_user_pages_remote-notask_struct.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-get_user_pages_remote-notask_struct.c`
Purpose: detects the Linux 5.9+ `get_user_pages_remote()` form with no `task_struct *`. Key symbols/deps: wrapper takes only `struct mm_struct *mm` plus `locked`. Integration/risk/study: combines with the prior remote-GUP probes to choose among several remote pinning call patterns.
