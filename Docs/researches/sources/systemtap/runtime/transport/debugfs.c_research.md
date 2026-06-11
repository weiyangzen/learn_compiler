# Research: sources/systemtap/runtime/transport/debugfs.c

Source group: `group-007659-c4991542184f`
Grouped report: `Docs/researches/groups/group-007659-c4991542184f_research.md`

## `sources/systemtap/runtime/transport/debugfs.c`
- Purpose: debugfs backend for the transport/control filesystem layer, creating the module directory, `.cmd` control file, and relay buffer files.
- Important symbols/config:
  - Control-file hook: `_stp_debugfs_ctl_write_fs()` always returns 0, so generic control queuing handles all messages.
  - FS registration: `_stp_debugfs_register_ctl_channel_fs`, `_stp_debugfs_unregister_ctl_channel_fs`.
  - Directory lifecycle: `_stp_debugfs_transport_fs_init`, `_stp_debugfs_transport_fs_close`, `_stp_debugfs_get_root_dir`, `_stp_debugfs_remove_root_dir`, `_stp_debugfs_get_module_dir`.
  - Locking hack: `_stp_lock_transport_dir` / `_stp_unlock_transport_dir` use a temporary `systemtap_lock` debugfs dir as a coarse lock.
  - Relay callbacks: `__stp_debugfs_relay_create_buf_file_callback`, `__stp_debugfs_relay_remove_buf_file_callback`.
- Dependencies:
  - Kernel `debugfs`, transport core hooks, uid/gid compatibility helpers, relay file operations.
  - Consumes `_stp_ctl_fops_cmd` from the control channel.
- Integration role:
  - Provides the concrete filesystem exposure for the control channel and per-CPU trace relay files when debugfs is the selected backend.
  - Ensures created dentries inherit `_stp_uid` / `_stp_gid`.
- Risks:
  - Root-dir synchronization is ad hoc; the “lock by creating a directory” scheme is simple but brittle.
  - Error handling around `debugfs_create_*` must cope with both `NULL` and `ERR_PTR` return styles.
  - Root directory lookup path depends on kernel internals such as `fs_supers` layout and `lookup_noperm` availability.
- Study notes: this file is backend glue; the actual message protocol remains in `control.c`.
