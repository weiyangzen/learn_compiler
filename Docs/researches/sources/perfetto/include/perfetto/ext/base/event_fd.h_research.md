# Research: sources/perfetto/include/perfetto/ext/base/event_fd.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/event_fd.h`
- Declares `EventFd`, a pollable wakeup primitive backed by `eventfd` where available and a pipe fallback on non-Linux UNIX platforms. Exposes `fd()`, `Notify()`, and `Clear()`.
- Integration is task-runner/IPC wakeup infrastructure. Risks: implementation is elsewhere, behavior differs by platform backend, and Windows/non-Linux handling is intentionally abstracted.
