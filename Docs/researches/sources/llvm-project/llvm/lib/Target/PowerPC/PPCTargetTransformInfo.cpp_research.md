# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetTransformInfo.cpp

Source group: `group-006558-33c65b9a3548`
Grouped report: `Docs/researches/groups/group-006558-33c65b9a3548_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetTransformInfo.cpp`
Implements PowerPC-specific `TargetTransformInfo` behavior used by LLVM mid-end cost modeling and legality queries. The file is mostly about steering loop transforms, vectorization, masked memory lowering, and immediate-cost decisions based on `PPCSubtarget` capabilities.

Important symbols/configuration:
- Hidden CLI knobs: `ppc-evl`, `ppc-pwr9-evl`, `ppc-vec-mask-cost`, `disable-ppc-constant-hoisting`, `ppc-enable-coldcc`, `ppc-lsr-no-insns-cost`, `min-ctr-loop-threshold`.
- `instCombineIntrinsic` canonicalizes PPC intrinsics into generic IR loads/stores/shuffles when safe, notably `lvx/stvx`, VSX loads/stores, and constant `vperm`.
- Immediate cost hooks: `getIntImmCost*` encode PPC-specific cheap-immediate cases such as 16-bit immediates, shifted 32-bit forms, rotate-and-mask patterns, and zero-comparison special cases.
- Vector/memory cost hooks: `vectorCostAdjustmentFactor`, `getVectorInstrCost`, `getMemoryOpCost`, `getInterleavedMemoryOpCost`, `getMemIntrinsicInstrCost`.
- Loop and ABI hooks: `isHardwareLoopProfitable`, `getUnrollingPreferences`, `canSaveCmp`, `areInlineCompatible`, `areTypesABICompatible`.

Dependencies:
- Uses `PPCSubtarget`, `PPCTargetMachine`, `PPCTargetLowering`, generic `BasicTTIImplBase`, `TargetSchedModel`, `ScalarEvolution`, `CodeMetrics`, `TargetLibraryInfo`, `VPIntrinsic`, and `HardwareLoopInfo`.
- Relies on data layout endianness for `vperm` lowering and vector-index cost rules.

Integration role:
- Feeds profitability/legality answers to vectorizer, unroller, LSR, InstCombine, hardware loop formation, memcmp expansion, masked load/store lowering, and inliner/ABI-related transforms.
- Acts as the PPC policy layer above generic TTI defaults, often delegating back to `BaseT` after PPC-specific adjustments.

Risks:
- Many heuristics are hidden behind command-line flags and CPU-directive checks; behavior can vary sharply across POWER generations.
- MMA types are intentionally treated as invalid/high-cost to avoid optimizer synthesis; callers must respect invalid/max costs.
- `areInlineCompatible` requires exact feature-bit equality, which is conservative and may block otherwise-safe inlining.
- Some costs are clearly heuristic (`mtctr` latency approximation, `P9PipelineFlushEstimate`, load-hit-store penalties, fixed prefetch distance).

Study notes:
- The EVL/VP path is narrow: only `vp_load`/`vp_store`, only PPC64, only specific vector element types, and only all-true masks.
- `getMemoryOpCost` is a good entry point for understanding how Altivec vs VSX alignment/misalignment tradeoffs are modeled.
- `isHardwareLoopProfitable` combines trip-count, instruction-count, intrinsic-presence, and branch-weight checks rather than a single threshold.
