# Research: sources/llvm-project/mlir/include/mlir/Conversion/SCFToOpenMP/SCFToOpenMP.h

## Purpose

`SCFToOpenMP.h` exposes the generated pass declaration for converting SCF parallel loops to OpenMP constructs.

## Important APIs and Data Structures

The header selects `GEN_PASS_DECL_CONVERTSCFTOOPENMPPASS` from `Passes.h.inc` and forward-declares `Pass`.

## Control Flow

Pass clients include this header to use the SCF-to-OpenMP pass. `Passes.td` defines the pass as a `ModuleOp` pass with a `num-threads` option and dependencies on OpenMP, LLVM, and memref dialects.

## Dependencies

Direct dependencies are `<memory>` and generated pass declarations. Semantic dependencies include SCF input loops, OpenMP output constructs, LLVM support operations, and memref handling.

## Integration Points

This pass fits in CPU parallelization pipelines that convert `scf.parallel` into OpenMP parallel/workshare IR before lowering OpenMP and LLVM-facing constructs further.

## Risks

Parallel loop semantics, reductions, memory effects, and thread-count configuration must map correctly to OpenMP. Missing dependent dialect loading can break pass execution.

## Test and Build Signals

Build signals include successful generated pass declaration inclusion. Test signals include `convert-scf-to-openmp` rewriting eligible SCF parallel loops and respecting the `num-threads` option.
