# Research: sources/llvm-project/mlir/examples/transform/Ch3/include/MyExtension.h

## Purpose
This header is the public C++ include for the Transform dialect tutorial Ch3 extension. It exposes generated declarations and the `registerMyExtension` hook used by the chapter tool.

## Important APIs/Data Structures
Important API is `void registerMyExtension(::mlir::DialectRegistry &registry)`. The header includes Transform dialect and Transform interface headers, then includes generated `.inc` files for types and operations.`GET_OP_CLASSES` controls generated operation class emission; Chapter 3 also uses `GET_TYPEDEF_CLASSES` for the custom handle type. It forward-declares `CallOpInterface`, `func::CallOp`, and `transform::OperationType` because the generated type/op declarations refer to them.

## Control Flow
Consumers include this header to make generated operation/type classes visible and to register the extension in a dialect registry before parsing or running transform IR that mentions the custom operations.

## Dependencies
Dependencies are MLIR bytecode op interface support, Transform dialect IR, Transform interfaces, and generated TableGen include files produced by the sibling include CMake file.

## Integration Points
The primary integration points are the chapter `transform-opt` executable, which calls `registerMyExtension`, and the chapter library implementation, which defines the generated method bodies and registration function.

## Risks
Risks include generated include availability, duplicate un-namespaced `registerMyExtension` names across chapters if included together, and ABI/compile failures if ODS declarations change without matching C++ implementations.

## Test/Build Signals
Build signals are successful inclusion of generated `.inc` files and successful linking of a translation unit that calls `registerMyExtension`.
