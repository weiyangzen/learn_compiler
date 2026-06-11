# Research: sources/lttng-ust/src/common/ringbuffer/api.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer/api.h`
- Convenience include wrapper that assembles backend, frontend, and frontend inline API pieces for client code.
- The comment explains why `frontend_api.h` is only included from within client contexts: it depends on client static inlines.
- Integration role is structural, not behavioral.
- Study note: this file is a boundary marker for compile-time layering in the ring-buffer subsystem.
