# Research: sources/systemtap/runtime/linux/uprobes-common.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/uprobes-common.c`
- Legacy/process-centric uprobe management tied to task_finder callbacks and per-process mappings.
- Main routines: `stap_uprobe_change_plus` registers uprobes/uretprobes for matching mappings, `stap_uprobe_change_semaphore_plus` updates SDT semaphores in writable mappings, and `stap_uprobe_change_minus` tears down mappings with `unmap_uprobe`/`unmap_uretprobe`.
- Callback glue: `stap_uprobe_process_found`, `stap_uprobe_mmap_found`, `stap_uprobe_munmap_found`, and `stap_uprobe_process_munmap` adapt task_finder events to uprobe lifecycle.
- Integration role: older style user-process probe tracking keyed by `stap_uprobe_tf` plus `stap_uprobe_specs`/`stap_uprobes`.
- Risks/study notes: heavy reliance on global arrays and linear scans (`MAXUPROBES`, spec arrays). Some slot-state handling (`spec_index == -1/-2`) is subtle and API-version dependent.
