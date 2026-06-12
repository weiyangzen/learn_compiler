# Research: sources/llvm-project/mlir/lib/Dialect/Quant/IR/QuantDialectBytecode.h

## Purpose
This private header declares the hook used to attach Quant dialect bytecode interfaces.

## Important APIs/data structures
The key API is `mlir::quant::detail::addBytecodeInterface(QuantDialect *dialect)`. It forward-declares `QuantDialect`.

## Control Flow
There is no runtime control flow in the header. It exposes a single function implemented in `QuantDialectBytecode.cpp` and called from dialect initialization.

## Dependencies
The header intentionally has minimal dependencies and only requires the Quant dialect forward declaration.

## Integration Points
`QuantOps.cpp` includes this header so `QuantDialect::initialize` can register bytecode support without exposing the implementation details in public Quant headers.

## Risks
Because it is a private library header, include path or namespace drift can break the connection between dialect initialization and bytecode registration. The function must remain synchronized with the implementation file.

## Test/build signals
Successful compilation of Quant IR verifies the declaration/definition match. Bytecode round-trip tests indirectly confirm that the declared hook is called during dialect initialization.
