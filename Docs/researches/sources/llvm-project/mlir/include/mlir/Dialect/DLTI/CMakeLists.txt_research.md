# Research: sources/llvm-project/mlir/include/mlir/Dialect/DLTI/CMakeLists.txt

## Purpose
Defines build generation for the Data Layout and Target Information dialect and its transform ops.

## Important APIs/Data Structures
Uses `add_subdirectory(TransformOps)`, `add_mlir_dialect(DLTI dlti)`, `add_mlir_doc`, TableGen generation of `DLTIAttrs.h.inc` and `DLTIAttrs.cpp.inc`, and `MLIRDLTIAttrsIncGen`.

## Control Flow
CMake first enters transform ops, then configures dialect generation and attribute definition generation from `DLTIAttrs.td`.

## Dependencies
Depends on MLIR dialect/TableGen CMake macros and local DLTI TableGen files.

## Integration Points
Generated attribute classes are included by `DLTI.h`; transform op generation is included by the DLTI transform extension header.

## Risks
Generated target names must match include paths. Attribute definitions and docs must stay tied to the `dlti` dialect name.

## Test/Build Signals
Build signals are generated DLTI dialect/attribute includes and docs, plus transform op generation from the child directory.
