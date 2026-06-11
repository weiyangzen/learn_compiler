# Research: sources/systemtap/task_finder.cxx

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/task_finder.cxx`
- Implements session-level “pseudo probe groups” used only to emit one-time module lifecycle hooks for task-finder and VMA tracking support.
- Key types: `task_finder_derived_probe_group` and `vma_tracker_derived_probe_group`, both derived from `generic_dpg<...>`, with `emit_module_init/post_init/exit` methods that write C code through `s.op`.
- Integration role: `enable_task_finder`, `enable_vma_tracker`, and `vma_tracker_enabled` toggle session pointers so other tapsets can request runtime support without generating duplicate init/exit code.
- Risks/study notes: these are coordination shims, not real probes. Correctness depends on only creating one group per session and on emitted helper symbols (`stap_start_task_finder`, `_stp_vma_init`, etc.) existing elsewhere.
