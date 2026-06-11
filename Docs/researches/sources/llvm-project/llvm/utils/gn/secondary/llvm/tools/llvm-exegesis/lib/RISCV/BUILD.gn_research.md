# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-exegesis/lib/RISCV/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-exegesis/lib/RISCV/BUILD.gn`
Purpose: builds `LLVMExegesisRISCV`. Key symbols: `RISCVGenExegesis`; sources include preprocessing/postprocessing plus `Target.cpp`. Dependencies: CodeGen, IR, Support, and internal RISCV generated macro-fusion/register-bank data and MCTargetDesc. Integration: richer RISCV-specific exegesis extension. Risks/study: explicit dependency on generated backend internals again signals layering tradeoffs.
