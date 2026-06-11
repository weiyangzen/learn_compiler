# Research: sources/lttng-tools/src/common/command-queue.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/command-queue.hpp`
- Purpose: generic thread-safe command queue with `eventfd` wakeups and optional synchronous completion via internal waiter/waker plumbing.
- Important symbols: `command_base::_complete()`, private `_set_waker()`, template `command_queue<CommandType>`, `send()`, `send_and_wait()`, `pop()`, `try_pop()`, `wake_fd()`.
- Dependencies/integration: requires `CommandType` derive from `command_base`; integrates with `common/eventfd.hpp`, `common/waiter.hpp`, `nonstd::optional`, mutex, and deque.
- Risks/study notes: `pop()` decrements the eventfd even when queue is empty, assuming caller only pops after a wake event; completion is consumer-driven and easy to deadlock if `_complete()` is forgotten; queue is move-only friendly, copy-disabled.
