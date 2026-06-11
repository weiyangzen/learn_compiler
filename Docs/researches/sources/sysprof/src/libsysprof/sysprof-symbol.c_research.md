# Research: sources/sysprof/src/libsysprof/sysprof-symbol.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-symbol.c`
- Concrete `SysprofSymbol` GObject implementation with readable properties for name, binary nick/path, kind, and computed tooltip text.
- Important behavior: `_sysprof_symbol_new()` normalizes empty path/nick to `NULL`, computes `simple_hash` from name plus optional nick, and expands `hash` with the basename of `binary_path`; `sniff_maybe_kernel_process()` heuristically tags process symbols that look kernel-owned.
- Integration role: shared symbol object used across callgraphs, symbol caches, and document symbolization output.
- Risks/study notes: `sysprof_symbol_dup_tooltip_text()` appends `binary_path` and `begin_address`, not symbol-relative offset; kernel-process detection is string-prefix heuristic only.
