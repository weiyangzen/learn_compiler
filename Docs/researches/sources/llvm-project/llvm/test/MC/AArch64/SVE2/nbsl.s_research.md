# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/nbsl.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/nbsl.s`
Purpose: positive encoding/disassembly coverage for `nbsl`, including a legal plain `movprfx` case. Integration role is opcode regression coverage for this four-Z-register logical instruction. Study note: unlike many files, only `.d` form is shown, implying the main concern here is opcode behavior rather than width matrix breadth.
