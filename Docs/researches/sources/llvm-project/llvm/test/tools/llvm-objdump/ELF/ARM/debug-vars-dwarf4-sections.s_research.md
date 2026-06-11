# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf4-sections.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf4-sections.s`
- Purpose: Full ARM assembly+DWARF4 fixture validating `llvm-objdump --debug-vars` when functions live in separate sections and variable locations are simple registers or location lists. It encodes `foo` and `bar` from `Inputs/debug.c` plus the relevant `.debug_*` sections by hand.
- Dependencies/integration/risk/study notes: Important integration points are `.text.foo`/`.text.bar`, `.debug_loc`, `.debug_abbrev`, `.debug_info`, `.debug_ranges`, and the explicit register-location opcodes. This is a rich study file for how objdump reconstructs source variable lifetimes across multiple sections using DWARF4 location lists.
