# Research: sources/systemtap/runtime/linux/uprobes-inode.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/uprobes-inode.c`
- Inode-based uprobe runtime (“STAPIU”), which tracks probes per target file inode rather than per-process virtual address.
- Core types: `stapiu_instance` (registered kernel uprobe consumer for an inode), `stapiu_process` (per-process mapping/base info for filtering and SDT semaphores), and `stapiu_consumer` (one logical probe family with finder criteria, inode/path/build-id matching, offsets, lists, locks, perf counters, and probe metadata).
- Key paths: prehandler/retprehandler dispatch into `stapiu_probe_handler`; `stapiu_register/unregister`; semaphore reads/writes via `__access_process_vm_noflush`; early registration in `stapiu_init`; consumer refresh/exit; task_finder-backed `process_found`, `mmap_found`, `munmap_found`, and `process_munmap`.
- Integration role: newer, more scalable user-probe model that registers against files early, then filters hits by process membership/build-id/mapping state.
- Risks/study notes: matching shared-library mappings is tricky; comments document multi-mmap `dlopen()` behavior and why build-id/name validation is memoized through `process_list`. Filtering in probe-hit fast path still uses linear process-list scans.
