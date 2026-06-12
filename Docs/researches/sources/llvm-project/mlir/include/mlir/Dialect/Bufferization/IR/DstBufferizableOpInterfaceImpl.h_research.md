# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/DstBufferizableOpInterfaceImpl.h

## Purpose
Provides a reusable external model for destination-style operations that are bufferizable.

## Important APIs/Data Structures
`DstBufferizableOpInterfaceExternalModel` derives from `BufferizableOpInterface::ExternalModel` and supplies default behavior for destination-style ops.

## Control Flow
Dialects can register this external model for ops that implement destination-style semantics. Bufferization then queries destination operands/results through the model rather than requiring each op to duplicate logic.

## Dependencies
It depends on `BufferizableOpInterface` and MLIR destination-style operation semantics at implementation time.

## Integration Points
Used by external model registration code to make destination-style ops participate in one-shot bufferization.

## Risks
The generic model is only correct for ops whose destination/result aliasing matches destination-style assumptions. Applying it too broadly can produce incorrect in-place decisions.

## Test/Build Signals
Compilation of external model registration and bufferization tests for destination-style ops validate it.
