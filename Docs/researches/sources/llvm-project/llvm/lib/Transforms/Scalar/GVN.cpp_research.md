# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/GVN.cpp

Source group: `group-006673-4e9ce6764dbf`
Grouped report: `Docs/researches/groups/group-006673-4e9ce6764dbf_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/GVN.cpp`
Core scalar `GVNPass` implementing global value numbering, load elimination, scalar PRE, load PRE, equality propagation, dead-edge reasoning, and some CFG cleanup. It uses a custom `ValueTable` rather than a separate VN analysis, with optional `MemoryDependenceAnalysis` or `MemorySSA` support for memory-sensitive numbering.

Important symbols/configuration:
- Command-line knobs: `enable-scalar-pre`, `enable-load-pre`, `enable-load-in-loop-pre`, `enable-split-backedge-in-load-pre`, `enable-gvn-memdep`, `enable-gvn-memoryssa`, plus limits like `gvn-max-num-deps`, `gvn-max-block-speculations`, `gvn-max-num-visited-insts`, `gvn-max-num-insns`.
- `GVNPass::Expression` is the structural VN key; it encodes opcode, type, value-numbered operands, and selected attributes.
- `AvailableValue` / `AvailableValueInBlock` model materializable replacements for load elimination (`SimpleVal`, `LoadVal`, `MemIntrin`, `UndefVal`, `SelectVal`).
- `LeaderMap` stores dominating representatives per value number.
- Major routines: `lookupOrAdd*`, `processInstruction`, `processLoad`, `processNonLocalLoad`, `PerformLoadPRE`, `performLoopLoadPRE`, `performScalarPRE`, `propagateEquality`, `iterateOnFunction`.

Dependencies/integration:
- Tight coupling with `AA`, `AssumptionCache`, `DominatorTree`, `LoopInfo`, `TargetLibraryInfo`, `OptimizationRemarkEmitter`.
- Memory handling is dual-mode: MemDep-based nonlocal load reasoning or MemorySSA-based expression hashing for loads/stores/readonly calls.
- Maintains `MemorySSAUpdater` and `DomTreeUpdater` when mutating IR/CFG.
- Supports both new PM (`run`) and legacy PM (`GVNLegacyPass`).

Risks/limitations:
- Comments note analysis-order sensitivity in `run`; changing `getResult` ordering can hurt effectiveness.
- Many heuristics are bounded for compile time, so PRE/load elimination can intentionally miss profitable cases.
- PRE refuses many cases: unsafe speculation, indirect branches, EH pads, backedge critical edges, unavailable phi-translation.
- Memory optimizations are conservative around atomics, volatile/ordered access, convergent calls, coroutines, ASan/HWASan, and implicit control flow.
- State invalidation is delicate: VN caches, leader tables, MemDep pointer caches, phi-translation cache, and dead-block handling all need synchronization.

Study notes:
- The file mixes classic CSE-style VN with PRE and path-sensitive equality propagation; it is not just redundancy elimination.
- `IsValueFullyAvailableInBlock` uses a tri-state speculative availability lattice to control recursive predecessor exploration.
- Load elimination logic is especially rich: it can forward from stores, loads, memintrinsics, allocas/lifetime starts, selects, and can synthesize SSA with inserted loads plus PHIs.
