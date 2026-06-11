# Research: sources/systemtap/runtime/linux/autoconf-relay_buf-per_cpu_ptr.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-relay_buf-per_cpu_ptr.c`
Purpose: detects relay channel buffer storage as a percpu pointer array. Key symbols/deps: `<linux/relay.h>`, `<linux/percpu.h>`, `BUILD_BUG_ON(sizeof(chan->buf) != sizeof(struct rchan_buf **))`, `per_cpu_ptr(chan->buf, cpu)`. Integration/risk/study: affects relay buffer lookup code; subtle because field type stays pointer-like.
