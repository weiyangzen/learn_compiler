# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/Transforms/ACCSpecializePatterns.h

## Purpose
`ACCSpecializePatterns.h` provides reusable rewrite pattern templates for OpenACC host/device specialization passes. The patterns remove, unwrap, or replace ACC operations that are not needed in specialized code.

## Important APIs/Data Structures
- `ACCOpReplaceWithVarConversion<OpTy>` replaces a data-entry op with its `var` operand, or erases it if unused.
- `ACCOpEraseConversion<OpTy>` erases no-result operations such as data-exit or runtime ops.
- `ACCRegionUnwrapConversion<OpTy>` inlines a single-block OpenACC region before the wrapper op after erasing its terminator.
- `ACCDeclareEnterOpConversion` erases `acc.declare_enter` and its associated `acc.declare_exit` token user.

## Control Flow
The replace-with-var pattern first defers if users still include data/host/compute/declare wrappers that validate data-entry operands; this avoids creating invalid IR mid-conversion. Region unwrap erases the terminator, inlines the block, and erases the wrapper. Declare conversion erases the exit op first if the enter token has one use.

## Dependencies
The header includes generated `OpenACC.h` and MLIR `PatternMatch.h`. It uses `OpRewritePattern`, `PatternRewriter`, `LogicalResult`, and concrete OpenACC op classes such as `DataOp`, `HostDataOp`, `KernelEnvironmentOp`, `ParallelOp`, `SerialOp`, `KernelsOp`, `DeclareEnterOp`, and `DeclareExitOp`.

## Integration Points
`Passes.h` declares pattern-population functions for host fallback, orphan-to-host, and device specialization; those implementations can instantiate these templates for specific operation classes. The patterns are shared between host and device paths to keep specialization behavior consistent.

## Risks
The templates assume operation shapes: `ACCOpReplaceWithVarConversion` requires `getVar()`, erase conversion requires zero results, and unwrap conversion requires a one-block region with a terminator. The deferral list in replace-with-var must stay synchronized with ops that verify data-entry operands, or pattern application order can cause verifier failures.

## Test/Build Signals
Build success validates template use against concrete ops. Rewrite tests should cover deferred replacement while wrappers still exist, successful replacement after wrappers are removed, region unwrapping for data/compute constructs, and declare enter/exit erasure with token use.
