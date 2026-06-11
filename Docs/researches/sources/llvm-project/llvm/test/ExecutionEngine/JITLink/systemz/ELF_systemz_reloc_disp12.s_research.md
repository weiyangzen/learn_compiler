# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_disp12.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_disp12.s`
Purpose: range test for `R_390_12` applied via explicit `.reloc .+2` on an `l` instruction. `decode_operand(main, 2)` must equal `DISP=0xFFF`, while `0x1000` must fail with “Pointer12 fixup”. Integration role: checks instruction-embedded displacement fixups, not just data relocations. Study note: the explicit relocation offset targets the instruction’s immediate field.
