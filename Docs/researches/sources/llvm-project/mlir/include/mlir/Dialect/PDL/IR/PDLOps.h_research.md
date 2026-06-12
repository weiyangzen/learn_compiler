# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDL/IR/PDLOps.h

## Purpose
Public C++ header exposing generated operation classes for the PDL dialect.

## Important APIs/Data Structures
Includes bytecode op interface support, PDL types, builders, op implementation utilities, symbol table support, and side-effect interfaces. It defines `GET_OP_CLASSES` and includes `PDLOps.h.inc`.

## Control Flow
No runtime logic is implemented in the header. Compile-time macro selection emits generated op class declarations.

## Dependencies
Depends on `PDLTypes.h`, MLIR builder/parser/printer infrastructure, `SymbolTable`, and side-effect interfaces.

## Integration Points
PDL dialect implementation, pattern lowering, bytecode support, verifiers, and clients manipulating PDL IR include this header to access classes such as `PatternOp`, `OperationOp`, `RewriteOp`, `ReplaceOp`, and `ApplyNativeRewriteOp`.

## Risks
Generated classes depend on the ODS declarations in `PDLOps.td`. If includes omit an interface used by generated code, this wrapper will fail to compile. Symbol and bytecode interfaces must remain in sync with generated traits.

## Test/Build Signals
Compilation of PDL dialect libraries and any code including `PDLOps.h` validates the wrapper. Operation parser/printer and verifier tests validate the generated classes it exposes.
