# Research: sources/systemtap/runtime/linux/autoconf-get_user_pages_remote-flags_locked.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-get_user_pages_remote-flags_locked.c`
Purpose: detects the added trailing `int *locked` parameter on `get_user_pages_remote()`. Key symbols/deps: `gupr_wrapper2(...)`, `<linux/mm.h>`, call with `..., vmas, locked`. Integration/risk/study: compatibility hinge for kernels after the `locked` change; note the distinct wrapper name to avoid collision with the non-locked probe.
