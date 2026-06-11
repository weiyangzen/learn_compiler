# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16HardFloat.cpp

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16HardFloat.cpp`
- Purpose: module pass that patches Mips16 hard-float interoperability by inserting return helpers and generating asm stubs for calls/functions crossing Mips16/Mips32 FP ABI boundaries.
- Important symbols/configuration: `Mips16HardFloat` pass, `FPReturnVariant`, `FPParamVariant`, `whichFPReturnVariant`, `whichFPParamVariantNeeded`, `swapFPIntParams`, `assureFPCallStub`, `createFPFnStub`, `fixupFPReturnAndCall`; attributes like `"mips16_fp_stub"`, `"nomips16"`, `"__Mips16RetHelper"`, `"saveS2"`.
- Dependencies: uses IR-level mutation (`ModulePass`, `CallInst`, `InlineAsm`, `Function::addFnAttr`), `TargetPassConfig` for target access, and target-machine endianness/PIC mode.
- Integration role: compensates for Mips16’s inability to directly execute FP register move sequences while still obeying ABI conventions for float/double and complex returns/parameters.
- Risks: logic is string- and attribute-driven, emits raw inline asm, and is sensitive to endian/PIC details; helper/stub naming conventions are ABI contracts rather than type-safe APIs; comments note inherited GCC-style complexity and incomplete PIC handling migration.
- Study notes: follow the pipeline in order: detect signatures, patch returns/calls, synthesize call stubs, synthesize function entry stubs. The helper naming scheme is central.
