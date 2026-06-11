# Research: sources/systemtap/runtime/linux/task_finder_map.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/task_finder_map.c`
- Small hashed cache used by task_finder syscall hooks to remember syscall entry arguments until syscall exit.
- Core structure: `struct __stp_tf_map_entry` keyed by `pid`, storing `syscall_no` and three arguments plus a `usage` count.
- Uses a fixed-size free list (`TASK_FINDER_MAP_ENTRY_ITEMS`, default 100) and a small hash table protected by `__stp_tf_map_lock` RW lock.
- Publicly used helpers: initialization, lookup by current task, add-or-bump on syscall entry, and usage-counted removal on exit/worker completion.
- Risks/study notes: fixed pool means overflow returns `-ENOMEM` and drops tracking. `__stp_tf_get_map_entry()` returns a pointer after releasing the read lock; safety depends on callers’ usage-count protocol and serialized add/remove patterns.
