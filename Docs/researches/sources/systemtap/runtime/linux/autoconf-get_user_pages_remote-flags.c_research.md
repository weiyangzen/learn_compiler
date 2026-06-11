# Research: sources/systemtap/runtime/linux/autoconf-get_user_pages_remote-flags.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-get_user_pages_remote-flags.c`
Purpose: checks whether `get_user_pages_remote()` switched from `write/force` to `gup_flags`. Key symbols/deps: `gupr_wrapper(...)`, `<linux/mm.h>`, remote-GUP call path. Integration/risk/study: build-time API discriminator for remote page pinning support; only signature shape is tested.
