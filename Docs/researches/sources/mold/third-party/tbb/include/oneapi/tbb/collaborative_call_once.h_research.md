# Research: sources/mold/third-party/tbb/include/oneapi/tbb/collaborative_call_once.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/collaborative_call_once.h`
- Purpose: specialized once-initialization primitive where non-winning threads help drain the winner’s task arena instead of passively blocking.
- Important symbols: `collaborative_once_runner`, `collaborative_once_flag`, `collaborative_call_stack_task<F>`, public `collaborative_call_once(flag, fn, args...)`.
- Dependencies: TBB internals around `task`, `task_arena`, `task_group_context`, `wait_context`, isolation helpers, plus atomics.
- Integration role: advanced synchronization utility for initialization work that can benefit from task collaboration under TBB scheduling.
- Risks: implementation is subtle and heavily stateful, with pointer-bit packing in `m_state`, lifetime extension via reference counts, and exception-sensitive state transitions; misuse after destroying the flag is guarded only by asserts in debug builds.
- Study notes: winner thread constructs arena/storage lazily, sets `m_is_ready` only after entering execution, and moonlighting threads call `assist()` to wait cooperatively inside the same arena.
