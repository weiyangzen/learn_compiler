# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v2-tu-index.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v2-tu-index.s`
Purpose: positive parser/dumper test for pre-standard version 2 `.debug_tu_index`. The single entry spans `TYPES`, `ABBREV`, `LINE`, and `STR_OFFSETS` columns. Dependency is TU-package index schema support distinct from CU indexes. Study note: it is structurally simple but keeps the old TU path alive.
