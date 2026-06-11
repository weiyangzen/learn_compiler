# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInlineAsmLowering.cpp

Source group: `group-006582-13cb0b060a31`
Grouped report: `Docs/researches/groups/group-006582-13cb0b060a31_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInlineAsmLowering.cpp`
- Purpose: custom inline-asm operand lowering for SPIR-V GlobalISel.
- Important symbols:
  - `SPIRVInlineAsmLowering::lowerAsmOperandForConstraint`.
  - Accepts raw `ConstantInt` and `ConstantFP`.
  - Special-cases `Intrinsic::spv_track_constant`: unwraps tracked constants so inline asm sees the literal operand instead of the intrinsic wrapper.
  - FP constants are emitted directly as `MachineOperand::CreateFPImm`; integer-like constants fall back to base `InlineAsmLowering`.
- Dependencies: `SPIRVInlineAsmLowering.h`, `SPIRVSubtarget.h`, LLVM `IntrinsicInst`, `IntrinsicsSPIRV`.
- Integration role: bridges LLVM inline asm operands to SPIR-V `OpAsmINTEL` lowering, especially when constants are wrapped for SPIR-V-specific tracking.
- Risks:
  - Only constant and `spv_track_constant` forms are handled; other SPIR-V-specific wrappers would fail.
  - No memory/reference-specific lowering logic appears here; that must be handled elsewhere.
- Study notes: pair this with `SPIRVTargetLowering::getConstraintType` and inline-asm opcodes in `SPIRVInstrInfo.td`.
