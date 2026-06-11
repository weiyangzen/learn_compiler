# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMatInt.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMatInt.cpp`
- Purpose: synthesizes instruction sequences to materialize 64-bit immediates efficiently.
- Important symbols: `LoongArchMatInt::generateInstSeq`.
- Dependencies: LoongArch opcode enums and `SignExtend64` helpers.
- Integration role: helper for codegen/MC logic that needs canonical immediate materialization sequences.
- Risks/study notes: optimization phase mutates a previously built sequence to use `BSTRINS_D`; logic is compact but subtle, especially around sign-extension equivalence and `TmpVal1/TmpVal2` search.
