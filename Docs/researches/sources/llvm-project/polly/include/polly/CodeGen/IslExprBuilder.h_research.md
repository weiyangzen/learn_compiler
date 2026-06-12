# Research: sources/llvm-project/polly/include/polly/CodeGen/IslExprBuilder.h

## Purpose
Declares `IslExprBuilder`, which lowers ISL AST expressions into LLVM IR values and access addresses.

## Important APIs/data structures
Defines maps `IDToValueTy` and `IDToScopArrayInfoTy`, optional `IDToSAI`, and methods such as `create`, `createBool`, `createAccessAddress`, `getType`, `getWidestType`, `setTrackOverflow`, `getOverflowState`, and `hasLargeInts`.

## Control flow
The builder maps ISL expression constructs to LLVM arithmetic, comparisons, booleans, selects, ids, integers, accesses, and address-of operations. It can track arithmetic overflow by updating an i1 state while creating add/sub/mul IR.

## Dependencies
Depends on Polly `IRBuilder`, SCoP helpers, ISL no-exceptions C++ wrappers, LLVM `DataLayout`, `ScalarEvolution`, `DominatorTree`, `LoopInfo`, basic blocks, binary operators, and value maps.

## Integration points
Used by `BlockGenerator` and `IslNodeBuilder` to materialize loop bounds, runtime checks, array subscripts, and transformed memory addresses.

## Risks
The documented default of signed 64-bit expression lowering can overflow for larger mathematical ISL expressions. ID-to-value and ID-to-array mappings must be complete for referenced parameters and arrays.

## Test/build signals
Validated by Polly codegen tests involving loop bounds, runtime checks, transformed accesses, and overflow-sensitive expressions.
