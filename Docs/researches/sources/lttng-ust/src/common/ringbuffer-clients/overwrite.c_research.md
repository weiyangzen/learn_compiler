# Research: sources/lttng-ust/src/common/ringbuffer-clients/overwrite.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/overwrite.c`
- Template instantiation for overwrite mode, per-CPU allocation, writer wakeup.
- Macro-only wrapper around `template.h`.
- Integration role is providing the default overwrite per-CPU transport registration and TLS allocator symbol names.
- Study note: behavior deltas versus `discard.c` are determined entirely by ring-buffer mode handling deeper in the frontend/backend.
