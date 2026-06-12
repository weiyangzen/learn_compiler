# Research: sources/llvm-project/mlir/lib/Dialect/DLTI/CMakeLists.txt

## Purpose
This CMake file defines the core DLTI dialect library and includes the DLTI transform ops subdirectory.

## Important APIs/data structures
The main target is `MLIRDLTIDialect`, built from `DLTI.cpp` and `Traits.cpp`. It declares dependency on generated DLTI includes through `MLIRDLTIIncGen`.

## Control flow
CMake first adds `TransformOps`, then declares the core dialect library, generated include dependency, and public link libraries.

## Dependencies
`MLIRDLTIDialect` links `MLIRIR` and `MLIRDataLayoutInterfaces`. The transform ops subdirectory defines its own target separately.

## Integration points
Other dialects, passes, and tools link this target to access DLTI attributes, dialect initialization, data-layout traits, and query helpers. The file also exposes transform op build integration by adding the nested directory.

## Risks
DLTI depends heavily on generated TableGen artifacts; stale or missing `MLIRDLTIIncGen` dependencies can cause include-order build failures. Any source added under the dialect implementation must be reflected here.

## Test/build signals
Successful build of `MLIRDLTIDialect` validates generated headers and linkage to data layout interfaces. Parser/verifier tests for `#dlti.*` attributes exercise the compiled code.
