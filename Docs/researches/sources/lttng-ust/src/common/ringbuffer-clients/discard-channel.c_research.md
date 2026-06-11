# Research: sources/lttng-ust/src/common/ringbuffer-clients/discard-channel.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/discard-channel.c`
- Template instantiation for discard mode with per-channel buffers and writer-driven wakeup.
- Macro set is identical in structure to the RT version, but `LTTNG_CLIENT_WAKEUP` is `RING_BUFFER_WAKEUP_BY_WRITER`.
- Integration and generated surface come from `template.h`.
- Useful comparison point for understanding which behaviors are parameterized versus shared.
