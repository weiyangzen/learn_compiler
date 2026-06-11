# Research: sources/systemtap/runtime/linux/autoconf-hrtimer-getset-expires.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-hrtimer-getset-expires.c`
Purpose: verifies availability of `hrtimer_get_expires()` and `hrtimer_set_expires()`. Key symbols/deps: `<linux/hrtimer.h>`, single helper `____autoconf_func`. Integration/risk/study: relevant for timer manipulation code that wants accessor APIs instead of struct-field access.
