# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r5/valid.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/valid.s`
Large golden test for `llvm-mc` on `-mcpu=mips32r5`, validating parser aliases, printed mnemonics, encodings, fixups, and selected `MCInst` opcode names. It exercises a very wide slice of the ISA: FP arithmetic/compare/convert ops, branch-likely forms, coprocessor/system instructions, pseudo-lowering (`add`/`sub`/`move`/`not`/`sgt*`), and `%hi/%lo` relocation syntax on loads/stores. Its integration role is broad regression coverage for the MIPS MC layer; main risks are monolithic brittleness, line/comment sensitivity, and a few explicitly-noted printer gaps such as `.set` handling.
