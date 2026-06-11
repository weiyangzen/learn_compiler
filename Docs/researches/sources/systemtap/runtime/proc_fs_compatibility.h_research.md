# Research: sources/systemtap/runtime/proc_fs_compatibility.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/proc_fs_compatibility.h`
Kernel compatibility shim for older `/proc` APIs where `struct proc_dir_entry` is not opaque. It backfills `proc_set_user`, `proc_remove`, `proc_create_data`, and `PDE_DATA`, gated by config probes such as `STAPCONF_PDE_DATA`, `STAPCONF_LINUX_UIDGID_H`, and `STAPCONF_PROC_CREATE_DATA`. Integration role is keeping procfs-related runtime code source-compatible across kernel eras; risks include direct field access into legacy `proc_dir_entry`, a simplified `proc_remove()` semantics note, and refcount assumptions via `LAST_ENTRY_COUNT`.
