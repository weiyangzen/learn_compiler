# Research: sources/llvm-project/mlir/include/mlir/Dialect/MemRef/TransformOps/MemRefTransformOps.h

## Purpose
Declares the C++ entry point and generated op classes for MemRef-related transform dialect operations.

## Important APIs/data structures
The header includes transform interfaces, transform types, bytecode interfaces, and op implementation support. It forward-declares `memref::AllocOp` and `transform::OperationType`, includes generated op classes via `GET_OP_CLASSES`, and declares `memref::registerTransformDialectExtension(DialectRegistry &)`.

## Control flow
No runtime algorithm is defined in this header. Runtime flow is registration-based: clients call the extension registration function to add MemRef transform operations to a `DialectRegistry`.

## Dependencies
Depends on Transform dialect headers, transform interfaces, bytecode op interface support, and generated `MemRefTransformOps.h.inc`.

## Integration points
Transform scripts and transform dialect extensions use this header to access ops such as MemRef allocation conversion, multibuffering, dead store cleanup, and loop-independent allocation rewrites.

## Risks
Registration must happen before transform IR using these ops is parsed. Generated op declarations must match methods implemented in C++ sources, especially custom `applyToOne` methods declared in the `.td` file.

## Test/build signals
Compilation of generated op declarations, parser tests for transform ops, and extension registration tests are key signals. Transform dialect bytecode tests may also cover included bytecode interfaces.
