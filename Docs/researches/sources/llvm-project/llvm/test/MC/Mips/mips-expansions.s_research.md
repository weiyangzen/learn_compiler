# Research: sources/llvm-project/llvm/test/MC/Mips/mips-expansions.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-expansions.s`
- Purpose/coverage: exhaustive MC assembler macro-expansion test for MIPS32r2 across little/big endian and PIC/non-PIC modes; `RUN` lines vary `-mattr=-xgot/+xgot`, and comments explicitly tie cases to `MipsAsmParser::expandLoadAddressReg`, `expandLoadAddressImm`, and `expandMemInst`.
- Integration/risk/study notes: validates emitted instruction sequences plus relocation/fixup kinds (`HI16`, `LO16`, `GOT`, `GOT_HI16`, `GOT_LO16`) for `la`, symbol loads/stores, branch-immediate rewrites, and unaligned `ulh/ulhu/ulw/ush/usw` pseudos; notable risk is brittleness from huge endian-sensitive encodings and documented known inefficiencies (`FIXME` identity `move $1,$1` after `loadImmediate`).
