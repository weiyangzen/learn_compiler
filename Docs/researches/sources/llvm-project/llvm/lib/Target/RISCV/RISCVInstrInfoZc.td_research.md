# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZc.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZc.td`
- Purpose: defines standard compressed `Zc*` instructions, mainly `Zcb`, `Zcmp`, and `Zcmt`.
- Important symbols/configuration: custom operands for `uimm8ge32`, `reglist`, `stackadj`, `negstackadj`; templates for compressed byte/halfword loads/stores and arithmetic (`RVZcArith_r`, `RVInstZcCPPP`); instructions like `C_ZEXT_*`, `C_SEXT_*`, `C_NOT`, `C_MUL`, `CM_PUSH/POP/POPRET/POPRETZ`, `CM_MVA01S/MVSA01`, `CM_JT/JALT`.
- Dependencies: relies on overlap decoder namespace `ZcOverlap`, compressed base classes, and standard extension predicates (`HasStdExtZcb/Zcmp/Zcmt/Zba/Zbb/Zmmul`).
- Integration role: provides assembler syntax plus compression rules from normal instructions (`MUL`, `SEXT_*`, `ADD_UW`, `LBU/LHU/LH/SB/SH`) into Zc encodings; also models special stack-reglist ops directly at MC level.
- Risks: `reglist/stackadj` parsing and encoding are bespoke and ABI-sensitive. `CM_PUSH/POP*` have large implicit use/def/scheduling footprints, so unwinding or prologue/epilogue interactions deserve scrutiny elsewhere.
- Study notes: treat `Zcb` and `Zcmp/Zcmt` separately; `Zcb` looks like ordinary compressed instruction work, while `Zcmp` introduces custom calling-convention-style stack/register packing.
