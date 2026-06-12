# Research: sources/llvm-project/mlir/lib/Dialect/Utils/CMakeLists.txt

## Purpose
Defines the shared `MLIRDialectUtils` library target for reusable MLIR dialect helper code.

## Important APIs/data structures
The target compiles indexing, reshape, structured op, static value, and verification utilities. It depends on `MLIRDialectUtilsIncGen`, which supplies generated enum or utility includes such as structured-op enum definitions.

## Control Flow
CMake registers a normal MLIR library, wires generated dependencies, and publicly links core IR support.

## Dependencies
Depends on generated dialect utility code and `MLIRArithDialect`; links `MLIRIR`. Source files also include affine maps, builders, attributes, shaped type interfaces, and matcher utilities.

## Integration Points
This library is reused by many dialects for shape/index math, reassociation validation, structured operation pattern recognition, mixed static/dynamic values, and verifier helpers.

## Risks
Because this is a central utility target, dependency mistakes can cascade into many dialect libraries. Adding new helper code may require updating link dependencies here.

## Test/build signals
Successful builds of dialects that link `MLIRDialectUtils` validate the target. Unit and dialect tests for reshapes, slices, packing, structured ops, and dynamic shape verification cover behavior.
