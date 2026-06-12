# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/IR/EmitCInterfaces.td

## Purpose
Defines the EmitC op interface used to mark operations that can participate in C-style expressions.

## Important APIs/Data Structures
The main definition is `CExpressionInterface`, with methods `hasSideEffects()` and `alwaysInline()`. Defaults mark operations as side-effecting and not always inline unless concrete ops override them.

## Control Flow
TableGen generates interface declarations/definitions. Expression transforms query the interface to decide whether an op can be folded into an `emitc.expression` and whether it must be inlined into users.

## Dependencies
Depends on MLIR `OpBase.td`.

## Integration Points
Integrated by `EmitC.td` operation traits, `EmitCInterfaces.h`, and EmitC expression transformation patterns.

## Risks
Conservative defaults avoid unsafe expression folding, but missing overrides can reduce optimization. Incorrectly returning no side effects can change C/C++ evaluation semantics.

## Test/Build Signals
Build signals include generated interface includes. Tests should cover expression formation with side-effecting, non-side-effecting, and always-inline operations.
