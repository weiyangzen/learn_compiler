# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/IR/CMakeLists.txt

## Purpose
This CMake file defines the `MLIROpenACCDialect` library, which builds the OpenACC dialect IR implementation.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIROpenACCDialect ...)` creates the dialect library.
- Source files are `OpenACC.cpp` and `OpenACCCG.cpp`.
- Generated dependencies include operation, enum, attribute, multi-paradigm/common, operation interface, and type interface TableGen outputs.

## Control Flow
CMake compiles the OpenACC IR implementation sources, makes generated TableGen artifacts prerequisites, and links public MLIR dependencies. There is no runtime control flow in this file.

## Dependencies
The target depends on `MLIROpenACCOpsIncGen`, `MLIROpenACCEnumsIncGen`, `MLIROpenACCAttributesIncGen`, `MLIROpenACCMPOpsInterfacesIncGen`, `MLIROpenACCOpsInterfacesIncGen`, and `MLIROpenACCTypeInterfacesIncGen`. It links `MLIRIR`, `MLIRGPUDialect`, `MLIRLLVMDialect`, `MLIRMemRefDialect`, `MLIRTransformUtils`, and `MLIROpenACCMPCommon`.

## Integration Points
This target is the core OpenACC dialect library consumed by analysis, transform, utility, and downstream compiler components. Its generated dependencies connect C++ implementations to TableGen-defined operations, attributes, enums, and interfaces.

## Risks
Generated dependency drift is the major risk: if new TableGen outputs are required but not listed, parallel builds may fail nondeterministically or headers may be missing. Public link dependencies must remain aligned with types and operations exposed by the dialect IR headers.

## Test/build signals
Successful build of `MLIROpenACCDialect` and its generated include dependencies is the primary signal. Failures around generated `.inc` files, OpenACC operation symbols, or GPU/LLVM/memref types often indicate this target needs dependency or link updates.
