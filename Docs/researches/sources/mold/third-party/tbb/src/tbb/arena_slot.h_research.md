# Research: sources/mold/third-party/tbb/src/tbb/arena_slot.h

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/src/tbb/arena_slot.h`
- Purpose: defines per-slot shared/private state and the local deque mechanics used by the scheduler.
- Important symbols/configuration: `EmptyTaskPool`, `LockedTaskPool`, `arena_slot_shared_state`, `arena_slot_private_state`, `spawn`, `prepare_task_pool`, `publish_task_pool`, `acquire_task_pool`, `lock_task_pool`, `reset_task_pool_and_leave`.
- Dependencies/integration role: central low-level container for owner/thief task exchange inside an arena.
- Risks/study notes: manual deque growth/compaction leaves `nullptr` holes and relies on assertions to maintain invariants; task-pool lock state is encoded by sentinel pointers, so misuse is catastrophic.
