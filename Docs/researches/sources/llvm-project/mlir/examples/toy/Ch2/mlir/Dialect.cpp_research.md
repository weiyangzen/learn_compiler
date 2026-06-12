# Research: sources/llvm-project/mlir/examples/toy/Ch2/mlir/Dialect.cpp

## Purpose
Implements the Toy dialect runtime behavior for Ch2: dialect initialization plus handwritten builders, parsers, printers, and verifiers promised by `Ops.td`.

## Important APIs/Data Structures
- `ToyDialect::initialize()` registers generated Toy operations through `GET_OP_LIST`.
- `parseBinaryOp()` and `printBinaryOp()` share assembly handling for `toy.add` and `toy.mul`.
- `ConstantOp::build`, `parse`, `print`, and `verify` manage dense floating tensor constants.
- `AddOp` and `MulOp` builders create unranked `f64` tensor results.
- `GenericCallOp::build` stores the callee as a symbol reference attribute.
- `FuncOp` delegates parsing/printing/building to MLIR function-interface helpers.
- `ReturnOp::verify()` checks parent function result compatibility.
- `TransposeOp::build()` and `verify()` enforce transposed ranked shapes when available.

## Control Flow
The dialect initializes by registering generated op classes. During textual parsing/printing, custom hooks translate compact Toy syntax into operation state and back. During verification, operation-specific checks run after construction or parsing; module verification in MLIR generation invokes these hooks.

## Dependencies
Depends on generated dialect/op `.inc` files, MLIR IR classes, op implementation support, function interface implementation helpers, attributes/types, and LLVM casting/STL utilities.

## Integration Points
Included in the chapter compiler target and required whenever `ToyDialect` is loaded. `MLIRGen.cpp` relies on the custom builders here, while `toyc.cpp` relies on parse/print hooks for Toy dialect `.mlir` input and output.

## Risks
Custom assembly parsers must stay aligned with ODS declarations and printers. Builder defaults to unranked tensor types can defer shape errors until later inference or verification. Return verification allows unranked compatibility, which is useful for inference but may delay strict type mismatch detection.

## Test/Build Signals
Build signal is successful compilation against generated `toy/Ops.cpp.inc`. Runtime signals include parsing and printing Toy dialect MLIR, `mlir::verify` catching invalid constants/returns/transposes, and `toyc-ch2 -emit=mlir` producing stable custom assembly.
