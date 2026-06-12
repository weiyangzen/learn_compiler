# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDL/IR/CMakeLists.txt

## Purpose
Configures TableGen generation and documentation for the PDL dialect operations and types.

## Important APIs/Data Structures
Uses `add_mlir_dialect(PDLOps pdl)` to generate dialect, op, and type declarations/definitions from the PDL ODS files. Uses `add_mlir_doc(PDLOps PDLOps Dialects/ -gen-dialect-doc)` to generate dialect documentation.

## Control Flow
The CMake commands register dialect generation first, then documentation generation.

## Dependencies
Depends on MLIR dialect-generation CMake macros and local TableGen files such as `PDLOps.td`, `PDLTypes.td`, and `PDLDialect.td`.

## Integration Points
Generated headers are included by `PDL.h`, `PDLOps.h`, and `PDLTypes.h`. Documentation generated here describes the user-visible PDL dialect.

## Risks
The dialect mnemonic `pdl` is part of textual IR and generated class naming. Generator target changes can break downstream includes expecting `PDLOps*.inc` names.

## Test/Build Signals
Successful generation of `PDLOpsDialect.h.inc`, `PDLOps.h.inc`, and type include files is the build signal. Parser/printer and verifier tests for PDL operations validate generated artifacts.
