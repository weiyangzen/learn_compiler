# Research: sources/mold/third-party/tbb/src/tbb/task_dispatcher.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/task_dispatcher.cpp`
- Purpose: exported task submission/dispatch entrypoints that connect user-visible task APIs to arena/slot/mailbox machinery.
- Important symbols/config: `spawn`, `submit`, `execute_and_wait`, `wait`, `execution_slot`, `current_context`; helper `spawn_and_notify`; resumable-task support includes `co_local_wait_for_all`, suspend-point initialization, and coroutine wait loop.
- Dependencies/integration/risk: depends on `task_dispatcher.h`, `waiters.h`, governor TLS, `arena_slot`, `task_proxy`, `small_object_allocator`, and critical-task streams. Integration role is the execution gateway into the scheduler. Risks: proxy-task path hands task ownership to mailbox/outbox and local pool simultaneously; comments note tasks may be destroyed by another thread immediately after mailing.
