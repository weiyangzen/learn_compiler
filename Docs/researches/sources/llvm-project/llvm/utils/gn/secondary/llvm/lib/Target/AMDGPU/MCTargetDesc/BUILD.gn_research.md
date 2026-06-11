# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AMDGPU/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AMDGPU/MCTargetDesc/BUILD.gn`
Purpose: builds `LLVMAMDGPUDesc`. Key symbols: TableGen for AMDGPU and R600 instr/register/subtarget info and asm/code emitters; `group("tablegen")` shares common generated data; note explicit extra dep on `:AMDGPUGenRegisterBank` because `AMDGPUMCExpr.cpp` indirectly needs it. Integration: MC layer for both AMDGPU and R600. Risks/study: the comment documents cross-layer leakage from backend register-bank data into MC code, a useful architectural warning.
