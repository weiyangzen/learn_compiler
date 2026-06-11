# Research: sources/mold/third-party/tbb/src/tbb/waiters.h

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbb/waiters.h`
Defines several waiter strategies used by the scheduler when threads have no immediate work: spinning/backoff only, sleeping on a monitor, and coroutine-aware suspension.

- Important symbols/configuration: `waiter_base` owns `arena& my_arena` and `stealing_loop_backoff my_backoff`; `outermost_worker_waiter` decides whether workers should leave or keep polling; `external_waiter` respects a `d1::wait_context`; `coroutine_waiter` exists under `__TBB_RESUMABLE_TASKS`.
- Dependencies: `oneapi/tbb/detail/_task.h`, `scheduler_common.h`, `arena.h`, `threading_control.h`; uses arena APIs like `is_empty`, `is_recall_requested`, `advertise_new_work`, `out_of_work`, and the waiting-threads monitor.
- Integration role: encapsulates “what a parked thread should do next” for different scheduler contexts. The worker path is especially tied to arena recall/retention policy and priority handling.
- Risks: behavior is timing-sensitive; delayed-leave logic mixes wall-clock polling with scheduler state and client activity, so regressions here can affect responsiveness or oversubscription; correctness also depends on `slot.task_pool` relaxed loads being sufficient.
- Study notes: start with `outermost_worker_waiter::continue_execution` and `pause`; they capture the main leave-vs-stay policy. `external_waiter` and `coroutine_waiter` layer alternative wakeup predicates on top of the same backoff/sleep base.
