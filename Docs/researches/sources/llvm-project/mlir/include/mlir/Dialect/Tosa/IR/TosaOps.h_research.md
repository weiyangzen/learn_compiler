# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/TosaOps.h

## Purpose
This header is the main public C++ declaration point for the MLIR TOSA dialect, generated TOSA op classes, generated attributes/types, custom traits, parser/printer helpers, and small construction utilities.

## Important APIs and Data Structures
The header includes generated `TosaEnums.h.inc`, `TosaOpsDialect.h.inc`, `TosaAvailability.h.inc`, `TosaInterfaces.h.inc`, `TosaAttributes.h.inc`, `TosaOpsTypesBase.h.inc`, and `TosaOps.h.inc`. It declares parsing/printing helpers for variable op type or initial value syntax. Custom traits include `TosaElementwiseOperator`, `TosaResolvableShapeOperands`, `TosaShapeOperator`, and `TosaShapeOperatorWithSameRanks`, backed by verifier functions. Utility APIs include `isa_tosa_shape_type`, `kInferableDimSize`, `createZeroPointTensor`, `createPadConstTensor`, `getVariableType`, and `getBitWidth`.

## Control Flow
Including this header brings generated TOSA dialect, attribute, type, interface, and op declarations into scope. Verifier traits call their associated verification functions during op verification. Builder and lowering code can call the utility functions to create constants, inspect variable types, or reason about tensor element bit widths.

## Dependencies
Dependencies include MLIR bytecode op interfaces, Quant types, dialect traits, matcher utilities, op definitions/implementation, type utilities, infer type, loop-like, side-effect and vector interfaces, and dialect conversion. It also depends heavily on generated includes emitted from TOSA TableGen files.

## Integration Points
This header is included by TOSA dialect implementations, passes, conversions, and clients constructing or inspecting TOSA IR. It is the C++ bridge from the declarative definitions in `TosaOpBase.td`, `TosaInterfaces.td`, and concrete op `.td` files to compiled code.

## Risks
Generated include order matters: enums and dialect declarations must be available before generated op classes and attributes that reference them. Trait verifier behavior affects all ops that use those traits. Utility functions that create constants must preserve expected quantization and element-type semantics for downstream legalization.

## Test and Build Signals
Build signals include successful compilation after all generated TOSA inc files are produced. Test signals should include op verification, trait verifier failures, variable op parse/print round trips, utility-created constants in generated IR, and conversions that depend on `getBitWidth` and zero-point/pad constants.
