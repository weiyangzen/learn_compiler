# Research: sources/systemtap/runtime/linux/autoconf-ring_buffer_lost_events.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-ring_buffer_lost_events.c`
Purpose: probes the `ring_buffer_peek()` form that accepts lost-event placeholders. Key symbols/deps: `<linux/ring_buffer.h>`, `ring_buffer_peek(NULL, 1, NULL, NULL)`. Integration/risk/study: ring buffer read-side ABI drift.
