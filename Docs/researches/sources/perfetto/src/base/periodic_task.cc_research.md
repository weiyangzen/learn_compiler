# Research: sources/perfetto/src/base/periodic_task.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/periodic_task.cc`
- Purpose: reusable periodic/one-shot scheduling helper atop `TaskRunner`, optionally suspend-aware via `timerfd`.
- Important symbols: `PeriodicTask::{Start, Reset, PostNextTask, RunTaskAndPostNext, ResetTimerFd}`, `Args`, helper `GetNextDelayMs`, `CreateTimerFd`.
- Dependencies: `TaskRunner`, wall/boot time, weak pointers, file descriptor watch support, `timerfd` on supported platforms.
- Integration role: abstracts repeated scheduling and phase alignment; falls back to `PostDelayedTask` when kernel timers are unavailable or fail.
- Risks: dual scheduling modes complicate lifecycle; generation counter and weak pointer are critical to avoid stale callbacks after reset/destroy. `GetNextDelayMs` aligns repeating tasks to wall-clock modulo period.
- Study notes: `start_first_task_immediately` runs callback synchronously in `Start`, independent of timer setup.
