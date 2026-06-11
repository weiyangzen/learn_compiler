# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AMDGPU/Disassembler/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AMDGPU/Disassembler/BUILD.gn`
Purpose: builds `LLVMAMDGPUDisassembler`. Key symbols: disassembler TableGen uses specialization and ignores certain operands, reflecting complex decoder generation requirements. Dependencies: CodeGen, MC, MCDisassembler, Support, AMDGPU desc/info/utils. Integration: target disassembly backend. Risks/study: decoder flags are more specialized than most targets, indicating nontrivial operand/decode handling.
