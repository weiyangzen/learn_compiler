# Research: sources/systemtap/runtime/procfs-probes.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/procfs-probes.c`
Implements runtime support for procfs-backed probes with serialized open/read/write behavior around `struct stap_procfs_probe`. Important symbols are `_stp_proc_open_file`, `_stp_proc_release_file`, `_stp_proc_read_file`, `_stp_proc_write_file`, `_stp_proc_fops`, and struct fields like `read_probe`, `write_probes`, `buffer`, `needs_fill`, `opencount`, `waitq`, and `lock`. It depends on procfs compatibility macros, kernel file APIs, and external helpers `_stp_proc_fill_read_buffer`/`_stp_process_write_buffer`; integration role is the file-ops adapter between `/proc` I/O and probe execution. Risks: `_stp_proc_open_file` always returns `0` even when `res` became an error, write handling temporarily increments the `write_probes` pointer in place, and only one opener is allowed at a time.
