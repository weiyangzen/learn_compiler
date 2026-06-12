# Research: sources/llvm-project/mlir/examples/toy/Ch2/include/toy/Ops.td

## Purpose
Defines the Ch2 Toy dialect and its MLIR operations using ODS/TableGen. This is the declarative source for generated operation classes, parsers/printers, builders, traits, and verifiers.

## Important APIs/Data Structures
- `Toy_Dialect` names the dialect `toy` with C++ namespace `::mlir::toy`.
- `Toy_Op` is the common base for Toy operations.
- Defines `ConstantOp`, `AddOp`, `FuncOp`, `GenericCallOp`, `MulOp`, `PrintOp`, `ReshapeOp`, `ReturnOp`, and `TransposeOp`.
- Uses MLIR interfaces/traits such as `FunctionOpInterface`, `IsolatedFromAbove`, `HasParent`, `Terminator`, `Pure`, and side-effect interfaces.
- Declares custom assembly formats, builders, verifiers, and extra class methods such as `ReturnOp::hasOperand()`.

## Control Flow
ODS records are consumed at build time by `mlir_tablegen`, which emits C++ declarations and definitions. Runtime behavior is supplied by generated code plus handwritten methods in `mlir/Dialect.cpp` for custom parsers, printers, builders, and verifiers.

## Dependencies
Includes MLIR `OpBase.td`, function interfaces, symbol interfaces, and side-effect interfaces. It is compiled through `include/toy/CMakeLists.txt` into generated `.inc` files.

## Integration Points
`toy/Dialect.h` includes generated op declarations; `mlir/Dialect.cpp` implements declared hooks; `mlir/MLIRGen.cpp` creates these ops; `toyc.cpp` loads the resulting dialect and parses/prints Toy IR.

## Risks
The ODS contract must match handwritten C++ hook signatures. `AddOp` and `MulOp` are not marked `Pure` until Ch3, limiting canonicalization assumptions in this chapter. Shape compatibility is mostly deferred to verifiers or later passes, so some invalid tensor shapes may survive initial construction as unranked tensors.

## Test/Build Signals
Build signal is `ToyCh2OpsIncGen` generating operation and dialect `.inc` files. Runtime signal is `toyc-ch2 -emit=mlir` printing operations with the custom assembly formats and verifiers rejecting invalid constants, returns, or transposes.
