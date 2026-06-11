# Research: sources/llvm-project/llvm/test/MC/Xtensa/Relocations/relocations.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Relocations/relocations.s`
This is the unresolved-symbol counterpart to `fixups.s`. It checks that Xtensa instructions against `func` produce `R_XTENSA_SLOT0_OP` relocations (plus `R_XTENSA_32` for `.long func`) and that the emitted fixup kinds still match the instruction family. Integration role: ABI correctness of relocation records and MC-layer fixup tagging. Risk is relocation overloading: many different instructions share `R_XTENSA_SLOT0_OP`, so fixup kind in the assembler is the more informative part.
