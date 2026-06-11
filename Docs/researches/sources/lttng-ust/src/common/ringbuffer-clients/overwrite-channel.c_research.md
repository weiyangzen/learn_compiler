# Research: sources/lttng-ust/src/common/ringbuffer-clients/overwrite-channel.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/overwrite-channel.c`
- Template instantiation for overwrite mode, per-channel allocation, writer wakeup.
- Macro-only file; all logic is inherited from the shared client template.
- Integration and risks mirror the RT sibling except wakeup policy.
- Study note: filename-to-transport-name mapping comes from `RING_BUFFER_MODE_TEMPLATE_STRING`.
