# Research: sources/llvm-project/mlir/lib/Dialect/Transform/TuneExtension/CMakeLists.txt

## Purpose
Defines the `MLIRTransformTuneExtension` dialect library target for the Transform dialect tuning extension.

## Important APIs/data structures
The target compiles `TuneExtension.cpp` and `TuneExtensionOps.cpp`. It depends on `MLIRTransformDialectTuneExtensionOpsIncGen`, which supplies generated op class definitions and op lists.

## Control Flow
CMake registers the dialect library, lists implementation sources, wires generated ODS output through `DEPENDS`, and publishes link dependencies.

## Dependencies
Links `MLIRIR` and `MLIRTransformDialect`. These support extension registration, generated op integration, transform interfaces, and operation implementations.

## Integration Points
Consumers link this target to register and use tuning transform operations such as knobs and alternatives.

## Risks
Missing generated dependencies would break builds that include generated op headers. Missing transform dialect linkage would surface as unresolved transform extension symbols.

## Test/build signals
A successful build of `MLIRTransformTuneExtension` validates source inclusion and generated op dependency ordering. Dialect parser/verifier/interpreter tests for tune ops are the best functional signal.
