# Research: sources/systemtap/runtime/linux/autoconf-relay-umode_t.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-relay-umode_t.c`
Purpose: checks whether relay/debugfs callback uses `umode_t` instead of `mode_t`. Key symbols/deps: `struct rchan_callbacks.create_buf_file`, `<linux/relay.h>`. Integration/risk/study: relay callback typedef drift probe.
