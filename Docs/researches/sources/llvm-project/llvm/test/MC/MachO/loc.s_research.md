# Research: sources/llvm-project/llvm/test/MC/MachO/loc.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/loc.s`
Purpose: verifies `.file` and `.loc` generate a `__debug_line` section with a relocation back to `__text`. The single `nop` at `.loc 2 64 0` anchors line-table state for file `foo` after file-number remapping. Study note: this is low-level line-program emission coverage.
