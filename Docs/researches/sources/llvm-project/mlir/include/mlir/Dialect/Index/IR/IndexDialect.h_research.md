# Research: sources/llvm-project/mlir/include/mlir/Dialect/Index/IR/IndexDialect.h

## Purpose

`IndexDialect.h` is the public C++ declaration header for the Index dialect class. It exposes the generated dialect declaration while keeping hand-written content minimal.

## Important APIs and Data Structures

- Includes `mlir/IR/Dialect.h` for the MLIR dialect base class.
- Includes `IndexOpsDialect.h.inc`, the generated dialect declaration fragment created from `IndexDialect.td` and `IndexOps.td`.

## Control Flow

Consumers include this header to register or reference the Index dialect. The generated include expands the dialect class declaration, including methods declared in the TableGen dialect record such as operation and attribute registration hooks.

## Dependencies

The file depends on the generated `IndexOpsDialect.h.inc` fragment and on the dialect definition in `IndexDialect.td`. It does not directly depend on op class declarations.

## Integration Points

The dialect declaration integrates with MLIR context dialect loading and with the generated operation definitions from `IndexOps.h.inc`. It is typically included by dialect registration code and passes that need the dialect class.

## Risks

Generated dialect declarations must match implementation fragments produced by `add_mlir_dialect(IndexOps index)`. If the TableGen target is not built, downstream includes fail. Hand-written additions should stay in the TableGen dialect record or matching C++ implementation to avoid split declarations.

## Test and Build Signals

Build signals include successful inclusion by Index dialect implementation and clients. Runtime signals include the dialect registering its operations and attributes correctly when loaded into an `MLIRContext`.
