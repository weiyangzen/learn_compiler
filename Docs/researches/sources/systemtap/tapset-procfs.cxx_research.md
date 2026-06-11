# Research: sources/systemtap/tapset-procfs.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-procfs.cxx`
- Purpose: implements `procfs(...).read` and `procfs(...).write` probes by generating procfs entries backed by SystemTap probe handlers or internal static buffers.
- Important symbols/config:
  - `procfs_derived_probe` stores `path`, `write`, `maxsize_val`, `umask`, and whether `$value` target-symbol handling was used.
  - `procfs_derived_probe_group` groups probes by procfs path into one `procfs_probe_set` with at most one read probe and multiple write probes.
  - Default path without explicit argument is `"command"`.
  - Default umasks differ for read (`0044`) vs write (`0022`).
- Dependencies:
  - Generated runtime includes `procfs.c`, `procfs-probes.c`, and an embedded early include of `procfs-probes.h`.
  - Uses `var_expanding_visitor` to map `$value` into synthetic helper calls or generated embedded functions.
- Integration role:
  - Read probes fill a buffer through `_stp_proc_fill_read_buffer`; write probes receive user data through `_stp_process_write_buffer`.
  - `use_internal_buffer()` lets other tapsets, notably python, expose a static C string via procfs without running a read body.
  - BPF runtime path replaces `$value` with tapset-library helper calls instead of embedded C functions.
- Risks:
  - Path validation is manual but thorough; undocumented subdirectory support still exists behind runtime comments and size limits.
  - In BPF runtime, read/write probes cannot coexist for the same path.
  - Buffer sizing and `.=` append behavior can trigger runtime errors if `.maxsize` is underestimated.
- Study notes:
  - This file is both a tapset implementation and a reusable service for other tapsets that need control/data channels.
  - Track the difference between read-probe body execution and `variable_name` internal-buffer mode.
