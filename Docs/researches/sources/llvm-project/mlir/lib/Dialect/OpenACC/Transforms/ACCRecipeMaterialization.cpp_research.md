# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCRecipeMaterialization.cpp

## Purpose
Materializes OpenACC private, firstprivate, and reduction recipes by cloning recipe regions into compute or loop regions, replacing abstract clause operands with concrete SSA values, and removing recipes after use.

## Important APIs/data structures
The pass `ACCRecipeMaterialization` uses `PrivateOp`, `FirstprivateOp`, `ReductionOp`, their recipe ops, `FirstprivateMapInitialOp`, `ReductionInitOp`, `ReductionCombineRegionOp`, `cloneACCRegionInto`, `SymbolTable`, `IRMapping`, `OpenACCSupport`, `DataBoundsOp`, and `GPUParallelDimsAttr`.

## Control Flow
For each compute construct or loop, `materializeForACCOp` clears clause operand lists and processes firstprivate, private, and reduction operands. `materialize` clones init/copy/destroy/combiner regions according to op kind, maps original variables and bounds triples, rewrites uses inside the target region, creates reduction init/combine operations, marks loops inside reduction recipes sequential, and erases the original clause op. After all constructs are processed, recipe symbols with no remaining uses are erased.

## Dependencies
Depends on Arith utilities, OpenACC utilities and loop utilities, symbol tables, loop-like interfaces, region utilities, and OpenACC support diagnostics.

## Integration Points
Consumes recipes produced by frontends or `ACCImplicitData`. It prepares IR for later device/host specialization by removing recipe indirection.

## Risks
Recipe block argument counts and bounds triples are asserted; malformed recipes can crash in assertions. Reduction destroy regions are NYI. Recipe removal assumes no remaining symbol uses and calls `llvm_unreachable` otherwise. Firstprivate mapping introduces an intermediate data op whose later handling must be ordered correctly.

## Test/build signals
Tests should cover private init/destroy, firstprivate init/copy/destroy with mapping, reductions in parallel and loop contexts, array-section bounds, recipe symbol removal, var-name preservation, and NYI for reduction destruction.
