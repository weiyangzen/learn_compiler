# Research: sources/lttng-tools/tests/regression/tools/sparse-buffer/test_sparse_buffer.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/sparse-buffer/test_sparse_buffer.py`
- Purpose: broad regression suite for sparse-buffer behavior, preallocation policy, reclaim policies, save/load persistence, explicit reclaim commands, and snapshot/rotation interactions.
- Important symbols: `wait_for_memory_reclaim_timer()` is the key synchronization primitive, attaching `gdb` to `ustconsumerd` and breaking on `lttng::consumer::memory_reclaim_timer_task::_run`; multiple XML-parsing helpers extract MI attributes like `preallocation_policy`, `reclaim_policy`, memory usage, and stream count.
- Dependencies/integration: requires `lttngtest`, raw MI XML from `list_session_raw()`, system tools (`pgrep`, `gdb`, `getconf`), and internal test-environment state like `test_env._sessiond.pid`; test variants span discard/overwrite, per-CPU/per-channel, and snapshot/non-snapshot.
- Risks/study notes: this file is timing-sensitive and platform-sensitive; many assertions depend on consumer timing, page size, and precise reclamation sequencing. It also relies on internal `lttngtest` methods/fields (`_mi_get_in_element`, `_Environment`, `_sessiond`), so helper refactors could break tests without LTTng behavior changes.
