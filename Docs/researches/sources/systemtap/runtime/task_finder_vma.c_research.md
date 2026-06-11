# Research: sources/systemtap/runtime/task_finder_vma.c

Source group: `group-007659-c4991542184f`
Grouped report: `Docs/researches/groups/group-007659-c4991542184f_research.md`

## `sources/systemtap/runtime/task_finder_vma.c`
- Purpose: RCU-protected hash map from `(task, VMA range)` to lightweight VMA metadata for task-finder / user-module tracking.
- Important symbols/config:
  - Compatibility shims: `atomic_try_cmpxchg`, `hlist_add_tail_rcu`, `atomic_fetch_add_unless`.
  - `struct __stp_tf_vma_entry`: refcounted VMA record with range, offset, truncated path, and opaque `user` pointer.
  - Table infrastructure: `__stp_tf_vma_map`, `__STP_TF_TABLE_SIZE`, per-bucket spinlocks.
  - CRUD helpers: `stap_initialize_vma_map`, `stap_destroy_vma_map`, `stap_add_vma_map_info`, `stap_extend_vma_map_info`, `stap_remove_vma_map_info`, `stap_find_vma_map_info`, `stap_find_vma_map_info_user`, `stap_drop_vma_maps`.
  - Executable lookup helper: `stap_find_exe_file`.
- Dependencies:
  - Uses `stp_helper_lock.h`, kernel RCU/hlist/fs helpers, optional kallsyms-resolved `get_mm_exe_file`.
  - Referenced by symbol lookup code for user-module relocation.
- Integration role:
  - Caches user-space mappings so symbol/line logic can translate sampled addresses without walking mm structures every time.
  - `user` field links entries back to `_stp_module` records.
- Risks:
  - Lifetime management is delicate: refcount decrement removes from hlist and frees with RCU.
  - Path storage truncates to `TASK_FINDER_VMA_ENTRY_PATHLEN`; matching on path elsewhere must tolerate truncation.
  - Some operations are allowed from atomic-ish contexts, so allocation and locking rules are constrained.
- Study notes: `__stp_tf_get_vma_map` macro is the core lookup primitive; nearly every public helper wraps it.
