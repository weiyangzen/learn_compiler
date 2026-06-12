# Research: sources/llvm-project/mlir/test/lib/Dialect/Shard/TestOpLowering.cpp

## Purpose
Provides Shard dialect op-lowering test passes for all-slice and process-multi-index operations.

## Important APIs/Data Structures
- `TestAllSliceOpLoweringPass` and `TestMultiIndexOpLoweringPass` are the pass wrappers.
- Uses `populateAllSliceOpLoweringPatterns` and `populateProcessMultiIndexOpLoweringPatterns`.
- Dependent dialect registration helpers include `registerAllSliceOpLoweringDialects` and `registerProcessMultiIndexOpLoweringDialects`.

## Control Flow
Each pass registers dependent dialects, populates the relevant Shard lowering pattern set, and greedily applies it to the operation.

## Dependencies
- Arith IR, Shard transforms, dialect indexing utilities, SymbolTable, Pass support, and GreedyPatternRewriteDriver.

## Integration Points
- Registered by `registerTestOpLoweringPasses()`.
- Built by the Shard test CMake target.

## Risks
- Lowering depends on symbol/indexing context; missing symbols or grid metadata can block rewrites.
- Pattern-only lowering may leave partially lowered Shard IR.

## Test/Build Signals
Test signal is Shard all-slice or multi-index ops rewritten into lower-level indexing/arith IR.
