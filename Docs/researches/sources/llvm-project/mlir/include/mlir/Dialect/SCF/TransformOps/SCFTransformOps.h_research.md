# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/TransformOps/SCFTransformOps.h

## Purpose
Public C++ header for SCF transform dialect extension operations.

## Important APIs/Data Structures
Includes bytecode op interface, transform types/interfaces, op implementation support, loop-like interface, generated `SCFTransformOps.h.inc`, and declares `registerTransformDialectExtension(DialectRegistry &registry)`.

## Control Flow
No transform algorithm is implemented here. The generated op classes expose transform operations; registration attaches the SCF extension to a dialect registry.

## Dependencies
Depends on transform dialect APIs, loop-like interface, bytecode op interface, and forward declarations for `func::FuncOp`, `scf::ForallOp`, `ForOp`, and `IfOp`.

## Integration Points
Used by transform dialect registration and implementation files applying SCF-specific loop transforms to payload IR.

## Risks
Extension registration must be performed for transform scripts to recognize these ops. Generated op declarations must match implementations of transform interfaces.

## Test/Build Signals
C++ compilation and generated include availability are build signals. Transform dialect tests should load/register the extension and apply operations such as loop peeling, pipelining, unrolling, and forall conversion.
