# Research: sources/llvm-project/mlir/include/mlir/Dialect/Complex/IR/CMakeLists.txt

## Purpose
Defines generation rules for the Complex dialect's ops, dialect docs, attributes, and enum declarations.

## Important APIs/Data Structures
Uses `add_mlir_dialect(ComplexOps complex)`, `add_mlir_doc`, `LLVM_TARGET_DEFINITIONS ComplexAttributes.td`, `mlir_tablegen` for `ComplexEnums` and `ComplexAttributes`, and `add_mlir_dialect_tablegen_target(MLIRComplexAttributesIncGen)`.

## Control Flow
CMake first establishes the Complex op/dialect generation target, then switches TableGen input to attributes and emits enum/attribute declaration and definition includes.

## Dependencies
Depends on MLIR CMake TableGen macros and the local `ComplexOps.td`/`ComplexAttributes.td` files.

## Integration Points
Feeds generated includes consumed by `Complex.h` and implementation files, and produces dialect documentation under the MLIR docs tree.

## Risks
Target naming must match includes such as `ComplexAttributes.h.inc` and `ComplexEnums.h.inc`. Missing dependencies cause generated-header races in parallel builds.

## Test/Build Signals
Build signals include successful generation of Complex op, dialect, enum, and attribute include files plus generated dialect documentation.
