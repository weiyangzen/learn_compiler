# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AMDGPU/Utils/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AMDGPU/Utils/BUILD.gn`
Purpose: defines `LLVMAMDGPUUtils`. Key symbols: searchable-table generator plus sources for asm/base info, delayed MC exprs, PAL metadata, and kernel code utilities. Dependencies: explicit dep on `AMDGPUGenRegisterBank`, BinaryFormat, CodeGen, IR, MC, Support, TargetParser, and `MCTargetDesc:tablegen` to avoid cycles. Integration: shared ISA/metadata utility layer used broadly within AMDGPU. Risks/study: comments again show generated register-bank data leaking into utility/base-info code.
