# Research: sources/perfetto/src/base/event_fd.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/event_fd.cc`
- Purpose: cross-platform wakeup/event primitive abstraction backed by Windows events, Linux `eventfd`, or a nonblocking pipe fallback.
- Important symbols: `EventFd::EventFd`, `Notify`, `Clear`.
- Dependencies/integration/risks/study notes: integrates with `ScopedPlatformHandle` and `Pipe`. Semantics are deliberately level/coalescing-style rather than counting-style in some backends, and failure handling is fatal except for benign `EAGAIN`.
