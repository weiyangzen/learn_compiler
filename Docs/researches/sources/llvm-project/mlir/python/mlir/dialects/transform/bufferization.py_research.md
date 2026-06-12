# Research: sources/llvm-project/mlir/python/mlir/dialects/transform/bufferization.py

## Purpose
Adds overloaded convenience constructors for bufferization transform extension ops.

## Important APIs/Data Structures
Replacement `EmptyTensorToAllocTensorOp` and `OneShotBufferizeOp` with target-only or explicit-result-type forms.

## Control Flow
Runtime dispatch checks whether the first argument is a `Type`; otherwise it chooses a default transform result type and treats the first argument as target before calling generated constructors.

## Dependencies
Generated bufferization transform ops, MLIR IR, parent `transform` module, ODS registration, and typing overload utilities.

## Integration Points
Extension module under `mlir.dialects.transform` for bufferization transform workflows.

## Risks
Overloads are type hints only; target/result ambiguity is resolved by a simple `isinstance(Type)` check; options are forwarded with little local validation.

## Test/Build Signals
Both overload forms, default result types, explicit result types, and option forwarding for one-shot bufferize.
