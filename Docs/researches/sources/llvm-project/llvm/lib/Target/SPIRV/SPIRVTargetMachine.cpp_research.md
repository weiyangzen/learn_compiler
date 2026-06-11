# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetMachine.cpp

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetMachine.cpp`
Purpose: target bootstrap plus pass-pipeline definition for SPIR-V codegen. `LLVMInitializeSPIRVTarget()` registers the three SPIR-V targets and initializes a long list of legacy and GlobalISel-related passes; `SPIRVTargetMachine` then enables GlobalISel, disables FastISel, and installs SPIR-V-specific pass builder callbacks.

Important symbols/configuration: `SPIRVPassConfig` customizes the pipeline heavily. It disables register allocation entirely (`createTargetRegisterAllocator` returns `nullptr`), disables multiple post-regalloc passes because the backend keeps virtual registers and does not tolerate passes that assume physical regs or alter `OpPhi` structure, and uses a custom `SPIRVInstructionSelect` that explicitly drops the normal RegBankSelect requirement. `addIRPasses()` and `addISelPrepare()` are the critical ordering points: shader mode gets address-space inference, loop simplification, `reg2mem`, region-exit merging, structurization, then mem2reg; all paths then run SPIR-V legalization/preparation passes and optionally pointer-cast legalization for logical SPIR-V.

Dependencies/integration role: this file ties together nearly every SPIR-V backend pass (`Regularizer`, `EmitIntrinsics`, `PrepareFunctions`, `PrepareGlobals`, `LegalizeImplicitBinding`, `PushConstantAccess`, `CBufferAccess`, structurizer, pre/post-legalizer passes). It is the control plane that decides which LLVM generic passes are safe before SPIR-V lowering and which SPIR-V-specific transformations must happen around GlobalISel.

Risks/study notes: pass ordering is fragile here. The comments make several invariants explicit: Vulkan shaders must eliminate illegal addrspace casts before MIR lowering; shader CFG is deliberately transformed into a structurizable form; and the backend assumes vregs survive end-to-end. The deprecated `spv-emit-nonsemantic-debug-info` flag remains as compatibility surface, but the comment says real handling now lives elsewhere.
