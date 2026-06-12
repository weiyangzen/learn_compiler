# Research: sources/llvm-project/mlir/include/mlir/Dialect/ControlFlow/IR/ControlFlow.h

## Purpose
Declares the ControlFlow dialect class include for MLIR's low-level `cf` dialect.

## Important APIs/Data Structures
The key API is the generated dialect class included through `ControlFlowOpsDialect.h.inc`.

## Control Flow
There is no local control flow; this header exposes the dialect declaration after including bytecode op interface and core dialect support.

## Dependencies
Depends on `mlir/Bytecode/BytecodeOpInterface.h`, `mlir/IR/Dialect.h`, and generated ControlFlow dialect declarations.

## Integration Points
Included by `ControlFlowOps.h`, dialect registration code, and users that need only the dialect declaration.

## Risks
Generated include availability and namespace consistency are the main risks.

## Test/Build Signals
Build signals are successful inclusion after TableGen generation. Dialect registration and parser tests validate runtime availability.
