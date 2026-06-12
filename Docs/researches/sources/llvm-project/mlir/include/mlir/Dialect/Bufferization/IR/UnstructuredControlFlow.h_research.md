# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/UnstructuredControlFlow.h

## Purpose
Provides helper external models for bufferizing operations with unstructured control flow and branch operands.

## Important APIs/Data Structures
`detail::getCallerOpOperands`, `OpWithUnstructuredControlFlowBufferizableOpInterfaceExternalModel`, and `BranchOpBufferizableOpInterfaceExternalModel` are the key declarations/templates.

## Control Flow
The models compute buffer types for block arguments from forwarded operands, gather aliasing branch operands for block arguments, and map branch operands to destination block arguments.

## Dependencies
It depends on `BufferizableOpInterface` and MLIR `ControlFlowInterfaces`, especially `BranchOpInterface` and successor operand ranges.

## Integration Points
Used by external models for control-flow ops so one-shot bufferization can reason about block arguments and branch forwarding.

## Risks
Loops and recursive forwarding can create buffer type inference cycles, so invocation-stack handling is important. Inconsistent incoming memory spaces are rejected and must surface as op errors.

## Test/Build Signals
Control-flow bufferization tests involving branch operands, block arguments, loops, and mismatched memory spaces validate these helpers.
