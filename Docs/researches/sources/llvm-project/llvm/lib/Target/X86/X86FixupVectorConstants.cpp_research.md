# Research: sources/llvm-project/llvm/lib/Target/X86/X86FixupVectorConstants.cpp

Source group: `group-006616-897a2145dc10`
Grouped report: `Docs/researches/groups/group-006616-897a2145dc10_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FixupVectorConstants.cpp`
Purpose: shrinks full-width vector constant-pool loads by replacing them with smaller constant loads plus broadcast, zero-upper scalar load, or sign/zero-extending load forms; it also converts EVEX memory-fold ops to broadcast-fold forms when possible.

Important symbols/configuration:
- `X86FixupVectorConstantsImpl::processInstruction` is the core dispatcher.
- Constant normalization helpers are substantial: `extractConstantBits`, `getSplatableConstant`, `rebuildConstant`, `rebuildSplatCst`, `rebuildZeroUpperCst`, `rebuildSExtCst`, `rebuildZExtCst`.
- `FixupEntry` tables encode candidate opcode, constant element count, memory bit width, and constant rebuild function.
- Feature gates are everywhere: `hasSSE2`, `hasSSE41`, `hasAVX2`, `hasDQI`, `hasBWI`, `hasVLX`, `hasAVX512`, `hasNoDomainDelayMov`, `hasOptSize`.

Dependencies/integration:
- Reads constants through `X86::getConstantFromPool`, rewrites constant-pool entries via `MachineConstantPool::getConstantPoolIndex`, and swaps MI descriptors.
- Uses `X86InstrFoldTables` for AVX512 broadcast-fold lookups.
- Sched model (`MCSchedModel`) influences profitability through `NewOpcPreferable`, balancing throughput/latency against constant-pool shrinkage.

Risks:
- Constant reconstruction is bit-level and permissive around `undef`; backend-only tolerance is explicit, but subtle type/bit-width mismatches would be easy to introduce.
- Many transforms depend on sorted `FixupEntry` tables by constant size; this is only `assert`-checked under `EXPENSIVE_CHECKS`.
- Profitability is heuristic: equal or near-equal scheduling cost defaults to smaller constants, which may not always be globally best.

Study notes:
- The file is essentially a large opcode-to-opcode reduction table backed by reusable constant-shape analyzers.
- It handles both data loads (`VMOV*`, `MOVDQ*`) and folded arithmetic/logical ops through `ConvertToBroadcast`.
- Good entry point for understanding constant-pool-aware post-RA peepholes in LLVM’s X86 backend.
