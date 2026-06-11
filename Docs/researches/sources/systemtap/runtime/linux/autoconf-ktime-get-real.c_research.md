# Research: sources/systemtap/runtime/linux/autoconf-ktime-get-real.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-ktime-get-real.c`
Purpose: detects `ktime_get_real_ts(struct timespec *)`. Key symbols/deps: `<linux/ktime.h>`, helper calling `ktime_get_real_ts(ts)`. Integration/risk/study: a timekeeping API probe for wall-clock retrieval.
