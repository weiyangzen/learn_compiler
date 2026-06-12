# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPInterfaces.h

## Purpose

`OpenMPInterfaces.h` declares OpenMP-specific operation interfaces and default external models. It imports generated interface declarations and provides default model templates for module offload and declare-target behavior.

## Important APIs and Data Structures

- Generated forward declarations from `OpenMPOps.h.inc` are enabled through `GET_OP_FWD_DEFINES`.
- `OpenMPOpsInterfaces.h.inc` supplies generated OpenMP operation interface declarations.
- `OffloadModuleDefaultModel` is an external model for `OffloadModuleInterface` on `mlir::ModuleOp`.
- `DeclareTargetDefaultModel<T>` is a templated external model for `DeclareTargetInterface` on arbitrary operation types.

## Control Flow

The header imports generated declarations and defines external model types. The model methods themselves are generated or provided through interface defaults; registration code elsewhere can attach these models to operations so generic code can query offload and declare-target behavior.

## Dependencies

It depends on `OpenMPClauseOperands.h`, `OpenMPOpsEnums.h`, MLIR dialect/op/pattern/symbol/control-flow/side-effect infrastructure, and generated `OpenMPOpsInterfaces.h.inc`.

## Integration Points

OpenMP dialect implementation and clients use this header to query operation interfaces instead of matching concrete operation classes. Offload utility functions rely on `OffloadModuleInterface` methods to set module metadata.

## Risks

External models must match the semantics expected by generated interfaces; overly broad default models can make operations appear to support offload metadata without meaningful overrides. Include cycles are a concern because offload utilities include this header and the main dialect header includes both.

## Test and Build Signals

Build signals include successful generation and inclusion of OpenMP interface `.inc` files. Test signals include interface-based offload module attribute manipulation, declare-target metadata handling, and generic passes dispatching through OpenMP operation interfaces.
