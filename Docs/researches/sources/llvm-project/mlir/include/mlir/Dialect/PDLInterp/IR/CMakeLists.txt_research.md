# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDLInterp/IR/CMakeLists.txt

## Purpose
Configures generation and documentation for the PDL interpreter dialect.

## Important APIs/Data Structures
Uses `add_mlir_dialect(PDLInterpOps pdl_interp)` to generate dialect/op classes and `add_mlir_doc(PDLInterpOps PDLInterpOps Dialects/ -gen-dialect-doc -dialect=pdl_interp)` for docs.

## Control Flow
The CMake flow registers dialect generation first, then documentation generation for the `pdl_interp` dialect.

## Dependencies
Depends on MLIR CMake dialect macros and local `PDLInterpOps.td`.

## Integration Points
Generated outputs are included by `PDLInterp.h` and consumed by PDL lowering and interpreter infrastructure.

## Risks
Dialect mnemonic `pdl_interp` and output prefix `PDLInterpOps` must match include paths. Incorrect doc dialect selection could generate incomplete or mislabeled documentation.

## Test/Build Signals
Successful generation of `PDLInterpOpsDialect.h.inc` and `PDLInterpOps.h.inc` is required. Parser/printer tests for interpreter ops validate generated classes.
