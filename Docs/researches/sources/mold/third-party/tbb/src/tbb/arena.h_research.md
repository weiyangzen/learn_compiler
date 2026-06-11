# Research: sources/mold/third-party/tbb/src/tbb/arena.h

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/src/tbb/arena.h`
- Purpose: declares arena storage, slot layout, worker-request flags, coroutine cache, and hot-path helpers for work advertisement and stealing.
- Important symbols/configuration: `arena_co_cache`, custom `atomic_flag`, optional `thread_leave_manager`, `arena_base`, `arena`, `advertise_new_work`, `steal_task`, `get_stream_task`.
- Dependencies/integration role: shared internal contract for the scheduler, task streams, mailboxes, observer list, threading control, and slot/task-dispatcher allocation layout.
- Risks/study notes: heavy use of custom atomics and placement/layout assumptions; `mailbox()` uses pointer arithmetic into storage preceding the arena object, so allocation geometry must stay exact.
