# Research: sources/llvm-project/polly/lib/Transform/MatmulOptimizer.cpp

## Purpose

`MatmulOptimizer.cpp` recognizes matrix-multiplication-like schedule bands in Polly SCoPs and rewrites their schedule trees toward a BLIS-style blocked form. It detects canonical matrix multiply access/dependence patterns, computes target-aware micro-kernel and macro-kernel parameters, applies band permutation/tiling, marks loops for vectorization behavior, and introduces packed temporary arrays plus copy statements for operands A and B.

The file also contains tensor-contraction detection helpers. That path can identify TC-like kernels when `polly-tc-opt` is enabled, but the exported `polly::tryOptimizeMatMulPattern` only returns a transformed schedule for the matrix multiplication path.

## Important APIs and Data Structures

- `polly::tryOptimizeMatMulPattern(isl::schedule_node Node, const TargetTransformInfo *TTI, const Dependences *D)`: exported entry point used by the schedule optimizer to attempt pattern-based optimization of a band node.
- `MatMulInfoTy`: records the four key memory accesses (`A`, `B`, `ReadFromC`, `WriteToC`) and schedule dimensions `i`, `j`, `k`.
- `TCInfoTy`: records tensor contraction operands, free index sets `I`/`J`, contracted index set `P`, dimension sizes, and operand index permutations.
- `MicroKernelParamsTy` and `MacroKernelParamsTy`: hold BLIS-style tile sizes (`Mr`, `Nr`, `Mc`, `Nc`, `Kc`).
- Key detection helpers include `isMatrMultPattern`, `containsMatrMult`, `containsOnlyMatMulDep`, `containsOnlyMatrMultAcc`, `isTCPattern`, and `containsTCInfoTy`.
- Key rewrite helpers include `optimizeMatMulPattern`, `createMacroKernel`, `createMicroKernel`, `isolateAndUnrollMatMulInnerLoops`, `optimizeDataLayoutMatrMulPattern`, `optimizePackedA`, and `optimizePackedB`.

## Control Flow

The entry point first optionally checks tensor-contraction detection for debug visibility. It then checks the matrix multiply option and calls `isMatrMultPattern`. Detection requires a single-map band at schedule depth zero with at least three members. The pattern checker validates the final write to C, the reads from A/B/C, scalar-only extra accesses, and loop-carried RAW or reduction dependences matching an accumulation along the reduction dimension.

If detection succeeds, `optimizeMatMulPattern` normalizes the band to original domain-dimension order, permutes schedule dimensions so `i`, `j`, and `k` occupy the expected innermost positions, computes target-specific kernel parameters, and applies macro then micro tiling. When useful cache blocking sizes are available, it computes the relation between original induction variables and transformed scatter dimensions, disables the normal loop vectorizer around the transformed loop, isolates and unrolls the micro-kernel loops, and rewrites data layout by adding packed A/B temporaries and copy statements.

Packing creates new `ScopArrayInfo` objects named `Packed_A` and `Packed_B`, uses `Scop::addScopStmt` to introduce copy statements, redirects the original operand reads with `MemoryAccess::setNewAccessRelation`, and grafts extension nodes into the schedule tree so the copy statements execute at the right transformed schedule positions.

## Dependencies

This file depends heavily on ISL C++ schedule, set, and map APIs; Polly SCoP data structures; `Dependences`; `ScheduleTreeTransform` helpers such as `tileNode`, `getPartialTilePrefixes`, `getIsolateOptions`, and `getDimOptions`; and `Simplify`'s `getAccessesInOrder`. It also queries LLVM `TargetTransformInfo` for vector register width and cache parameters, and the LLVM `DataLayout` for operand type sizes.

Command-line options control hardware defaults and enablement: target FMA latency/throughput, cache sizes and associativity, vector register width, matrix multiply enablement, tensor contraction enablement, and dependence computation quota.

## Integration Points

The direct integration point is `ScheduleOptimizer.cpp`, whose `ScheduleTreeOptimizer::optimizeBand` calls `tryOptimizeMatMulPattern` for pattern-optimizable bands. When a transformed schedule is returned, the caller increments matrix multiplication statistics, marks dependence information as changed, and later hoists extension nodes.

The transformations mutate the `Scop` model by creating arrays, adding copy statements, and assigning new access relations. This means downstream code generation sees both the new schedule tree and the updated memory access model.

## Risks

The recognizer is intentionally strict: partial writes, unexpected scalar/array accesses, multiple or malformed dependences, non-root schedule bands, and unsupported tensor-contraction forms are rejected. This lowers miscompile risk but misses many semantically valid kernels.

The implementation assumes enough static structure to derive constant dimension sizes and target parameters. Poor or missing cache/vector information falls back to conservative tile sizes, and invalid macro parameters skip packing. Because the pass rewrites schedules and access relations together, any mismatch between transformed scatter dimensions and packed access maps would be high impact.

ISL operation limits affect tensor dependence checks through `OptComputeOut`; quota exhaustion can prevent recognition. The file also relies on memory access order from `getAccessesInOrder`, so changes to scalar/array access ordering semantics could affect pattern matching.

## Test and Build Signals

Useful test signals are Polly lit tests that run `-polly-opt-isl` with `-polly-pattern-matching-based-opts`, `-polly-matmul-opt`, and optionally target cache/register options, then check optimized schedule output and generated packed arrays/copy statements. Debug output under `DEBUG_TYPE "polly-opt-isl"` should report detected matrix multiplication patterns.

Build coverage should compile this file with ISL no-exception C++ bindings and LLVM TTI APIs. Runtime validation should include kernels that are accepted, kernels rejected for partial writes or wrong dependences, and kernels where packing is skipped because macro parameters collapse to one.
