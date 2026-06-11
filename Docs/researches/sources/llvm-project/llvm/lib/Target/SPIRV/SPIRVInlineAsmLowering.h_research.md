# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInlineAsmLowering.h

Source group: `group-006582-13cb0b060a31`
Grouped report: `Docs/researches/groups/group-006582-13cb0b060a31_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInlineAsmLowering.h`
- Purpose: declaration of SPIR-V inline-asm lowering adapter.
- Important symbols:
  - `class SPIRVInlineAsmLowering : public InlineAsmLowering`.
  - Constructor takes `const SPIRVTargetLowering&`.
  - Overrides `lowerAsmOperandForConstraint(...)`.
- Dependencies: LLVM `InlineAsmLowering`, forward declaration of `SPIRVTargetLowering`.
- Integration role: the target-specific extension point allowing SPIR-V to customize operand conversion for inline assembly.
- Risks: header is thin; behavior is entirely in the `.cpp`, so correctness depends on callers wiring this lowering class into the target pipeline.
- Study notes: minimal API surface; use as declaration context only.
