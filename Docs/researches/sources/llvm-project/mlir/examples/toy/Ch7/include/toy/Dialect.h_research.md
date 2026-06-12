# Research: sources/llvm-project/mlir/examples/toy/Ch7/include/toy/Dialect.h

## Purpose
Declares the chapter 7 Toy dialect interface to MLIR, including generated operation classes and the custom `toy.struct` type.

## Important APIs/Data Structures
Includes generated `toy/Dialect.h.inc` and `toy/Ops.h.inc`. Declares `mlir::toy::StructType`, a `Type::TypeBase` with `get`, `getElementTypes`, `getNumElementTypes`, and static name `toy.struct`.

## Control Flow
This header is declarative. Runtime behavior for parsing, printing, verification, inlining, folding, and type storage lives in `Dialect.cpp` and generated op definitions.

## Dependencies
Depends on MLIR dialect, symbol table, bytecode, call, cast, function, side-effect interfaces, builtin types, and the Toy shape inference interface.

## Integration Points
Included by MLIRGen, lowerings, shape inference, combiners, and the compiler driver. It is the central public header for using Toy ops and types.

## Risks
Generated includes must exist before compilation. `StructType` storage is forward-declared here and must match `Dialect.cpp`. Ch7 code assumes `StructType` is registered in `ToyDialect::initialize`.

## Test/Build Signals
Compile and TableGen generation validate declarations. Runtime parser/printer tests for `!toy.struct<...>` and struct operations validate the custom type contract.
