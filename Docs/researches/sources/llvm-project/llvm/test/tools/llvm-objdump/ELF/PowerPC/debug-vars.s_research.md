# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/PowerPC/debug-vars.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/PowerPC/debug-vars.s`
Purpose: PowerPC64 analogue of the ARM `--debug-vars` test, using DWARF4 with function descriptors in `.opd`. Important pieces are `foo`, `bar`, `.debug_loc*`, location expressions using `DW_OP_regx` for PowerPC registers, and expected variable overlays showing `S3/S4/S5`. Integration role is cross-target coverage for debug-var rendering and PPC-specific register naming; risk is high brittleness from `.opd`, register-number mapping, and column layout.
