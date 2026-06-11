# Research: sources/systemtap/runtime/procfs.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/procfs.c`
Creates and tears down procfs command channels under a module directory, with optional legacy support for slash-separated subdirectories. Key pieces are `_stp_create_procfs`, `_stp_close_procfs`, `_stp_pde[]`, `_stp_num_pde`, `_stp_procfs_lookup`, and compile-time gating on path lookup/procfs API feature macros. It depends on kernel namei/proc APIs plus compatibility shims and uid/gid helpers; integration role is global procfs object lifecycle for the runtime. Risks: mutating `path` in place when splitting on `'/'`, silent success when `proc_create_data()` returns `NULL` because entry “already created,” and fixed-capacity tracking via `STP_MAX_PROCFS_FILES`.
