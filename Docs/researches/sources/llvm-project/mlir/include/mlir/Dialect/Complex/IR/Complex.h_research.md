# Research: sources/llvm-project/mlir/include/mlir/Dialect/Complex/IR/Complex.h

## Purpose
Declares the public C++ include surface for the MLIR Complex dialect.

## Important APIs/Data Structures
The file includes generated dialect, enum, op, and attribute classes through `ComplexOpsDialect.h.inc`, `ComplexEnums.h.inc`, `ComplexOps.h.inc`, and `ComplexAttributes.h.inc` using the standard `GET_*` macros.

## Control Flow
There is no local algorithm; inclusion order exposes the dialect class first, then enum declarations, op classes, and attribute classes to users of the dialect.

## Dependencies
Depends on bytecode op interfaces, Arith IR, builtin types, op implementation support, infer-type and side-effect interfaces, plus generated files from Complex TableGen rules.

## Integration Points
Included by Complex dialect implementations, conversion passes, canonicalization code, and clients constructing or matching complex ops.

## Risks
Generated include order is important: op declarations may depend on dialect/enums, and attributes must match the TableGen-generated storage/API definitions.

## Test/Build Signals
Compilation of users including `Complex.h` validates generated includes. Dialect parser/printer and op verifier tests exercise the complete public surface.
