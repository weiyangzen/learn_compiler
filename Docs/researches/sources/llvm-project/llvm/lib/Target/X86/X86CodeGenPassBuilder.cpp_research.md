# Research: sources/llvm-project/llvm/lib/Target/X86/X86CodeGenPassBuilder.cpp

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86CodeGenPassBuilder.cpp`
- X86 target-specific codegen pipeline builder for the new pass manager, wiring target passes into IR, ISel, Machine SSA, pre/post-regalloc, pre-emit, and asm-printer stages.
- Notable integration points: IR adds AMX lowering, interleaved-access and partial-reduction optimizations, indirect-branch expansion, CFGuard, and optional JMC instrumentation; machine pipeline adds TLS cleanup after ISel, `X86CmovConversionPass` in ILP opts, `X86CallFrameOptimizationPass` and `X86AvoidStoreForwardingBlocksPass` pre-regalloc, and `X86CompressEVEXPass`/`X86AvoidTrailingCallPass` late.
- Study notes and risks: this file is the best map for pass ordering constraints; many target passes are still marked `TODO` for NPM porting, so visible behavior here is only the currently migrated subset.
