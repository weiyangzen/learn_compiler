# Research: sources/lttng-ust/src/common/ringbuffer-clients/discard.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/discard.c`
- Template instantiation for discard mode with per-CPU buffers and writer-driven wakeup.
- Same structure as `discard-rt.c`, but uses writer wakeups instead of periodic timer wakeups.
- Integration is via generated transport registration.
- Risk/study note: wakeup mode changes consumer latency/overhead tradeoffs without altering the shared packet/event header logic.
