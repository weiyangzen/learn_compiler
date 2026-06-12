# Research: sources/llvm-project/mlir/test/mlir-pdll/CodeGen/CPP/include/ods.td

## Purpose
Provides an attribute-interface ODS fixture for PDLL C++ codegen tests.

## Important APIs/Data Structures
Defines `TestAttrInterface` as an `AttrInterface`.
Local definitions observed: `TestAttrInterface`.

## Control Flow
Included by PDLL codegen inputs that need an attribute interface symbol.

## Dependencies
Depends on `mlir/IR/OpBase.td`.

## Integration Points
Located under a PDLL include directory excluded from direct lit execution.

## Risks
Minimal fixture; renaming the interface breaks PDLL tests that reference it.

## Test/Build Signals
PDLL C++ codegen tests should resolve the `TestAttrInterface` symbol.

Source length: 3 lines.
