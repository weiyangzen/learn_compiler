# Research: sources/mold/third-party/tbb/src/tbb/arena.cpp

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/src/tbb/arena.cpp`
- Purpose: core scheduler arena implementation: slot ownership, worker lifecycle, work advertisement, nested arena execution, and public `task_arena` bridge functions.
- Important symbols/configuration: `arena::process`, `on_thread_leaving`, `out_of_work`, `request_workers`, `enqueue_task`, `task_arena_impl::{initialize,terminate,attach,execute,wait,max_concurrency}`, `nested_arena_context`, `delegated_task`.
- Dependencies/integration role: ties together `governor`, `threading_control`, `task_dispatcher`, observers, mailboxes, waiters, default task-group contexts, and optional NUMA/core binding.
- Risks/study notes: the comments document hard-won destruction/refcount invariants; many workerless/mandatory-concurrency corner cases exist; nested execution paths and delegated fallback execution are especially subtle.
