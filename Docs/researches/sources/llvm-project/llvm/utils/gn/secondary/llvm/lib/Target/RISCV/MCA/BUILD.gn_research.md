# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/RISCV/MCA/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/RISCV/MCA/BUILD.gn`
Purpose: defines `LLVMTargetRISCVMCA`. Key symbols: `RISCVCustomBehaviour.cpp` and explicit dep on `RISCVGenRegisterBank` because of indirect header inclusion. Dependencies: CodeGen, MC, MCParser, MCA, Support, RISCV desc/info. Integration: RISCV extension to generic MCA toolchain. Risks/study: comment again documents generated-backend data leaking into ostensibly analysis-only code.
