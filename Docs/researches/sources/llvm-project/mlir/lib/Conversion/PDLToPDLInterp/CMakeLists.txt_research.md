# Research: sources/llvm-project/mlir/lib/Conversion/PDLToPDLInterp/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRPDLToPDLInterp` conversion library. It builds the PDL-to-PDLInterp conversion implementation and its predicate analysis/support files.

## Important APIs/data structures
- `add_mlir_conversion_library(MLIRPDLToPDLInterp ...)` declares the target.
- Source files are `PDLToPDLInterp.cpp`, `Predicate.cpp`, `PredicateTree.cpp`, and `RootOrdering.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at `mlir/Conversion/PDLToPDLInterp`.
- `DEPENDS MLIRConversionPassIncGen` provides generated conversion pass declarations.
- Public links include `MLIRIR`, `MLIRInferTypeOpInterface`, `MLIRPDLDialect`, `MLIRPDLInterpDialect`, and `MLIRPass`.

## Control Flow
CMake assembles the conversion library from the main lowering source and helper analysis sources, connects generated pass dependencies, and publishes the PDL/PDLInterp dialect dependencies needed by consumers.

## Dependencies
The target depends on core IR, infer-type interfaces, PDL dialect definitions, PDLInterp dialect definitions, and pass infrastructure. The helper source list indicates the conversion uses predicate construction, predicate tree organization, and root ordering to generate interpreter IR.

## Integration Points
This library is the build unit for pipelines that compile declarative PDL patterns into executable PDLInterp form. It links both source and target dialects so tools can run the conversion pass and materialize interpreter operations.

## Risks
Because this file only defines the build target, correctness risk is mostly dependency drift. Omitting helper sources would likely compile the target without key predicate/root-ordering logic or fail at link time. Missing `MLIRInferTypeOpInterface` would affect patterns that depend on inferred result types.

## Test/build signals
Build success of `MLIRPDLToPDLInterp` confirms the source set and generated pass declarations are wired correctly. Functional tests should run PDL-to-PDLInterp conversion on patterns that require predicate tree construction, root ordering, and inferred type handling.
