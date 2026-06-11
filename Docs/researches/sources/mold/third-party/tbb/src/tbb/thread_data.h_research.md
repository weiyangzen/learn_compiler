# Research: sources/mold/third-party/tbb/src/tbb/thread_data.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/thread_data.h`
- Purpose: per-thread scheduler state object for workers and external threads, plus per-thread task-group context list management.
- Important symbols/config: `context_list` with `epoch`, `m_mutex`, orphan/destroy logic; `thread_data` fields include arena attachment, mailbox, RNG, observer pointer, `small_object_pool_impl`, `context_list`, optional post-resume action state, and `my_default_context`. Inline helpers attach/detach arena and dispatcher and propagate task-group state.
- Dependencies/integration/risk: depends on `rml_base.h`, scheduler common types, arena/mailbox, intrusive lists, and small-object pool. Integration role is the scheduler’s TLS payload and RML `job`. Risk areas are lifetime/orphan rules for `context_list`, self-owned allocator teardown, and the many raw pointers that are intentionally poisoned on destruction for debug checking.
