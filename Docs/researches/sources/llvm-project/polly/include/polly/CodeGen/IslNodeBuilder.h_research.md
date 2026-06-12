# Research: sources/llvm-project/polly/include/polly/CodeGen/IslNodeBuilder.h

## Purpose
Declares `IslNodeBuilder`, the translator from ISL AST nodes to generated LLVM IR control flow and statement bodies.

## Important APIs/data structures
Defines `SubtreeReferences`, `addReferencesFromStmt`, and `IslNodeBuilder`. Important members include `IslExprBuilder`, `BlockGenerator`, `RegionGenerator`, scalar/escape maps, `IDToValue`, `ValueMap`, `ParallelSubfunctions`, and outside-loop iteration maps.

## Control flow
The builder adds parameters, creates runtime conditions, walks ISL AST nodes, generates loops/ifs/blocks/user statements, preloads invariant loads, allocates new arrays, creates new access expressions, materializes parameters and out-of-SCoP loop IVs, and finalizes generated scalar state.

## Dependencies
Depends on Polly block and expression builders, SCoP detection diagnostics, LLVM analysis/IR classes, ISL AST types, `Scop`, `ScopStmt`, `MemoryAccess`, and `InvariantEquivClassTy`.

## Integration points
This is the main structural codegen layer between `IslAstInfo` and lower-level block/loop generators.

## Risks
Correctness relies on consistent remapping of original induction variables to generated IVs, complete materialization of referenced values, and safe handling of parallel subfunction captures.

## Test/build signals
Validated by Polly code-generation tests covering transformed schedules, runtime checks, invariant loads, OpenMP generation, and non-affine region handling.
