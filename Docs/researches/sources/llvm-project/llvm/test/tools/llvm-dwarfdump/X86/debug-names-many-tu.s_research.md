# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-many-tu.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-many-tu.s`
- Purpose/role: verifies dumping of local and foreign type-unit lists in `.debug_names`.
- Key points: one name index references a CU, two local TUs by section offset, and two foreign TUs by signature; `.debug_info` contains matching DWARF5 type units. Good reference for the rarely used TU-list portions of the name-index header.
