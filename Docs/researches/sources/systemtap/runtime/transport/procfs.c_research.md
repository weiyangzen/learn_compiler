# Research: sources/systemtap/runtime/transport/procfs.c

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/transport/procfs.c`
- Purpose: procfs-backed transport/control implementation for SystemTap runtime. It creates `/proc/systemtap/<module>`, exposes `.cmd`, and hosts relay trace files.
- Important symbols: `_stp_proc_dir_exists()` probes procfs path existence across kernel API variants; `_stp_mkdir_proc_module()` creates the module directory and caches both `proc_dir_entry*` and resolved `struct path`; `_stp_procfs_register_ctl_channel_fs()` creates `.cmd`; `p_r_files` maps per-CPU relay dentries back to proc entries; `__stp_procfs_relay_create_buf_file_callback()`/`remove_*()` bridge relay callbacks to procfs.
- Dependencies/config: heavy autoconf branching via `STAPCONF_*` for path lookup APIs, `proc_ops` vs `file_operations`, `module_mutex` export, relay ABI, and uid/gid helpers. Depends on `relay_v2.c` callbacks and transport globals like `_stp_uid`, `_stp_gid`, `_stp_subbuf_size`.
- Integration role: selected from `transport.c` when procfs is preferred/forced; provides the procfs half of the debugfs/procfs abstraction used by relay transport.
- Risks/study notes: race handling around `/proc/systemtap` creation is subtle and kernel-version-specific; there are typoed error strings (`systemap`) but logic still targets `/proc/systemtap`; `inode->i_private` is assigned after `proc_create()`, so open-time NULL checks in relay code are required.
