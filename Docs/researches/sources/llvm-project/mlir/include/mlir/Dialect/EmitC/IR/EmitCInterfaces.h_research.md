# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/IR/EmitCInterfaces.h

## Purpose
Declares generated C++ op interface classes for EmitC.

## Important APIs/Data Structures
The key generated interface is included through `EmitCInterfaces.h.inc`; from the TableGen file this includes `CExpressionInterface`.

## Control Flow
There is no local control flow. The header includes op definition support, opens the `mlir::emitc` namespace, and pulls in generated interface declarations.

## Dependencies
Depends on `mlir/IR/OpDefinition.h` and generated interface includes.

## Integration Points
Included by `EmitC.h` and operation implementations that query expression-interface methods.

## Risks
Generated interface names and namespace must match the TableGen definitions. Users must include this before generated ops that declare the interface.

## Test/Build Signals
Build signals are successful generation/inclusion of `EmitCInterfaces.h.inc`. Tests for expression-forming transforms exercise interface dispatch.
