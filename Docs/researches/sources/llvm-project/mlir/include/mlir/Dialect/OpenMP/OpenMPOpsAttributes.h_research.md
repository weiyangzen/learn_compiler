# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPOpsAttributes.h

## Purpose
Provides the public C++ include wrapper for generated OpenMP operation attribute classes.

## Important APIs/Data Structures
The header includes `OpenMPOpsEnums.h` and MLIR builtin attributes, then defines `GET_ATTRDEF_CLASSES` before including `OpenMPOpsAttributes.h.inc`. The important data structures are generated attribute definitions for OpenMP op-related attributes; this header does not declare hand-written classes.

## Control Flow
There is no runtime control flow. The compile-time flow is include-guard protection, dependency inclusion, macro selection, and expansion of generated attribute class declarations from the `.inc` file.

## Dependencies
Depends on OpenMP enum declarations and `mlir/IR/BuiltinAttributes.h`. The generated include must be produced by the dialect TableGen pipeline from OpenMP attribute definitions.

## Integration Points
Consumers include this header to name and manipulate generated OpenMP attributes in C++ dialect implementation, parsing/printing, verification, and transforms. It also connects enum-backed attributes to their enum declarations.

## Risks
The header is intentionally thin; most risks are build-graph risks. If the `.inc` file is stale or not generated before consumers compile, OpenMP dialect builds fail. Attribute/enum dependency order matters because generated attributes may reference generated enum attribute classes.

## Test/Build Signals
Successful compilation of OpenMP dialect sources is the primary signal. TableGen generation of `OpenMPOpsAttributes.h.inc` and tests that parse/print OpenMP attributes provide coverage for the generated classes exposed here.
