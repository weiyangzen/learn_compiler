# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/RISCV/AsmParser/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/RISCV/AsmParser/BUILD.gn`
Purpose: builds `LLVMRISCVAsmParser`. Key symbols: `RISCVGenAsmMatcher` plus dep on `RISCVGenCompressInstEmitter`; parser source `RISCVAsmParser.cpp`. Dependencies: MC, MCParser, Support, RISCV desc, TargetParser. Integration: assembler-side support for both normal matching and compressed-instruction handling. Risks/study: compressed-instruction emitter is shared/generated in an unusual way and matters outside codegen.
