# Research: sources/lttng-ust/src/common/ringbuffer-clients/overwrite-rt.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/overwrite-rt.c`
- Template instantiation for overwrite mode, per-CPU allocation, timer wakeup.
- Enables CPU IDs in packet headers through `RING_BUFFER_CLIENT_HAS_CPU_ID`.
- Integration uses the same generic client callbacks with different configuration constants.
- Study note: per-CPU + overwrite is the most latency-oriented combination among the visible variants.
