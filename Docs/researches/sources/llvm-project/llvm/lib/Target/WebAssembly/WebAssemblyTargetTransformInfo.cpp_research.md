# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetTransformInfo.cpp

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetTransformInfo.cpp`
Purpose: implements WebAssembly-specific `TargetTransformInfo` cost modeling, unrolling policy, and one intrinsic combine for optimizer guidance.

Important symbols/configuration:
- Cost hooks: `getPopcntSupport`, `getNumberOfRegisters`, `getRegisterBitWidth`, `getArithmeticInstrCost`, `getCastInstrCost`, `getMemoryOpCost`, `getShuffleCost`, `getInterleavedMemoryOpCost`, `getVectorInstrCost`, `getPartialReductionCost`
- Policy hooks: `enableMemCmpExpansion`, `getPreferredExpandedReductionShuffle`, `getUnrollingPreferences`, `supportsTailCalls`, `isProfitableToSinkOperands`
- InstCombine hook: `instCombineIntrinsic`
- Helper `simplifyWasmSwizzle`

Dependencies:
- `WebAssemblySubtarget`/`WebAssemblyTargetLowering`
- LLVM cost-table helpers and `InstCombiner`
- WebAssembly intrinsics via `IntrinsicsWebAssembly.h`

Integration role:
- Supplies optimizer-visible wasm-specific costs, especially for SIMD128 vector lowering patterns.
- Rewrites constant `wasm_swizzle` / `wasm_relaxed_swizzle` intrinsics to `shufflevector` when semantics permit.

Risks:
- Many costs are heuristic and approximate; optimizer quality depends directly on these tables.
- `relaxed_swizzle` combine intentionally refuses masks with indices above 15 because runtime-chosen relaxed semantics may not match a fixed compile-time shuffle.
- Vector shift costs penalize non-uniform counts due to scalar-only shift-count support.
- Partial reduction support is narrow and returns invalid for many cases, leaving optimization opportunities untapped.

Study notes:
- The large conversion and shuffle tables encode backend knowledge about how wasm SIMD maps to extmul/extend/narrow/shuffle sequences.
- The intrinsic combine is conservative about relaxed SIMD semantics; that comment is important for correctness reasoning.
- `supportsTailCalls()` is feature-gated solely by subtarget `hasTailCall()`.
