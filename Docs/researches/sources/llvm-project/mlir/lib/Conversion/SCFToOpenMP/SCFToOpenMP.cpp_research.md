# Research: sources/llvm-project/mlir/lib/Conversion/SCFToOpenMP/SCFToOpenMP.cpp

## Purpose
This file implements the `ConvertSCFToOpenMPPass`, lowering `scf.parallel` loops and `scf.reduce` reductions into OpenMP dialect operations. It recognizes common reduction combiners, creates `omp.declare_reduction` symbols, wraps loop bodies in `omp.parallel`, `omp.wsloop`, and `omp.loop_nest`, and leaves OpenMP plus LLVM-compatible reduction storage in place.

## Important APIs/data structures
Important helpers include `matchSimpleReduction`, `matchSelectReduction`, `declareReduction`, `createDecl`, `addAtomicRMW`, and `ParallelOpLowering`. Reduction declarations use `omp::DeclareReductionOp` with initializer, combiner, and optional atomic reduction regions. Neutral values are built from `FloatAttr`, `IntegerAttr`, `DenseElementsAttr`, and LLVM constants, including vector splats.

## Control Flow
The pass builds one rewrite pattern, `ParallelOpLowering`, then applies it with `walkAndApplyPatterns`. The lowering first validates reduction init types, declares all reductions, allocates per-reduction stack storage with `LLVM::AllocaOp`, clones reduction combiner logic into the loop body, erases the original `scf.reduce`, constructs the OpenMP parallel/worksharing/loop nest hierarchy, inlines the original SCF region, then loads final reduction variables and replaces the `scf.parallel` results.

## Dependencies
The implementation depends on SCF, OpenMP, LLVM IR dialect, MemRef `alloca_scope`, Arith, SymbolTable support, slice/reduction matching, affine loop analysis utilities, and walk pattern rewrite infrastructure.

## Integration Points
It is exposed through `mlir/Conversion/SCFToOpenMP/SCFToOpenMP.h` and generated conversion pass definitions from `Passes.h.inc`. It integrates with later OpenMP and LLVM lowerings by producing OpenMP loop/reduction constructs and LLVM allocation/load/store/atomic operations.

## Risks
Only recognized reductions are converted; unsupported combiner shapes fail. Atomic reduction support excludes vector types. Reduction init types must be LLVM-compatible. The pass also validates after rewriting that no `scf.parallel`, `scf.reduce`, or `scf.reduce.return` remains, so partial lowering defects become pass failures.

## Test/build signals
Build requires the OpenMP, LLVM, SCF, MemRef, Arith, and transform libraries. Useful tests should cover arithmetic, bitwise, signed/unsigned min/max, floating min/max, vector reductions, unsupported reductions, explicit `numThreads`, and post-conversion rejection of leftover SCF reduction ops.
