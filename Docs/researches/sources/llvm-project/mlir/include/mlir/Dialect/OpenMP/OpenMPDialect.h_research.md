# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPDialect.h

## Purpose

`OpenMPDialect.h` is the main C++ include for the MLIR OpenMP dialect. It collects generated dialect, type, operation, clause operand, and type-interface declarations along with common OpenACC/OpenMP interfaces and OpenMP-specific utilities.

## Important APIs and Data Structures

- Generated includes provide `OpenMPOpsTypes.h.inc`, `OpenMPOpsDialect.h.inc`, `OpenMPTypeInterfaces.h.inc`, and `OpenMPOps.h.inc`.
- `OMP_LOOP_WRAPPER_OPS` lists operations implementing `LoopWrapperInterface`: `WorkshareLoopWrapperOp`, `LoopOp`, `WsloopOp`, `SimdOp`, `DistributeOp`, and `TaskloopWrapperOp`.
- `OMP_OUTLINEABLE_OPS` lists outlineable operations: `ParallelOp`, `TeamsOp`, `TaskOp`, and `TargetOp`.
- `decodeCli(Value cli)` returns a tuple of `NewCliOp`, generator operand, and consumer operand for canonical loop info values.

## Control Flow

The header itself has no implementation flow. Include order is important: dependencies and generated type definitions are included before dialect and operation declarations. The macros group operation classes for interface-related implementation code elsewhere.

## Dependencies

It depends on LLVM dialect support, shared OpenACC/OpenMP atomic and recipe interfaces, OpenMP interfaces, OpenMP offload utilities, MLIR core IR/pattern/symbol/control-flow/side-effect interfaces, and LLVM OpenMP device constants. It also depends on generated `.inc` files from OpenMP TableGen targets.

## Integration Points

Most OpenMP dialect clients include this header to access operation classes, types, dialect registration, and utility declarations. It is also the bridge from generated TableGen artifacts to hand-written C++ implementation and pass code.

## Risks

Generated include ordering is fragile; operation declarations need prior type and dialect declarations. The operation-list macros must stay synchronized with actual interface implementations or generic interface code may omit operations. `decodeCli` exposes canonical loop info wiring, so users depend on its tuple semantics matching loop transformation operations.

## Test and Build Signals

Build signals are successful compilation of any target including `OpenMPDialect.h` and generation of all referenced `.inc` files. Test signals include dialect registration, operation parsing/printing, canonical loop transformation tests, and interface dispatch over the macro-listed operations.
