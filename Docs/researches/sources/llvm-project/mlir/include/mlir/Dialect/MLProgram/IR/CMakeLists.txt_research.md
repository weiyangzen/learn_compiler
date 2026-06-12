# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/IR/CMakeLists.txt

## Purpose
This file defines TableGen generation for MLProgram dialect operations, documentation, attributes, and types. It is responsible for producing the generated headers and implementation include files consumed by `MLProgram.h`, `MLProgramAttributes.h`, and `MLProgramTypes.h`.

## Important APIs/data structures
Build macros include `add_mlir_dialect(MLProgramOps ml_program)`, `add_mlir_doc`, `mlir_tablegen`, and `add_mlir_dialect_tablegen_target`. Generated artifacts include `MLProgramOpsDialect.h.inc`, `MLProgramOps.h.inc`, attribute declaration/definition includes, and type declaration/definition includes.

## Control flow
CMake sets `LLVM_TARGET_DEFINITIONS` to `MLProgramOps.td`, emits dialect/op targets and docs, then switches to `MLProgramAttributes.td` for attrdef declarations/definitions, and finally to `MLProgramTypes.td` for typedef declarations/definitions.

## Dependencies
The file depends on the MLIR TableGen and dialect CMake macro infrastructure. It directly depends on `MLProgramOps.td`, `MLProgramAttributes.td`, and `MLProgramTypes.td`, which in turn include the dialect base definitions.

## Integration points
Generated include files are included by public MLProgram headers and by implementation translation units. The generated documentation integrates with MLIR dialect docs under `Dialects/`.

## Risks
Incorrect target definitions can generate stale or mismatched includes. If a new attribute/type/op TableGen file is added but not wired here, public headers may fail to include generated declarations or docs may omit dialect content.

## Test/build signals
CMake generation, TableGen target creation, and compilation of MLProgram IR users validate this file. Documentation generation also verifies that `MLProgramOps.td` remains parseable for dialect docs.
