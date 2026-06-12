# Research: sources/llvm-project/mlir/lib/Transforms/CMakeLists.txt

## Purpose
This CMake file builds the central `MLIRTransforms` library and includes the `Utils` transform subdirectory.

## Important APIs/data structures
It invokes `add_subdirectory(Utils)` and declares `add_mlir_library(MLIRTransforms ...)` with transform implementation sources including canonicalization, CSE, inlining, LICM, mem2reg, SCCP, SROA, symbol passes, and utility-facing passes. It depends on generated pass/interface headers and links public MLIR analysis, interface, pass, support, transform utility, and UB dialect libraries.

## Control Flow
CMake first adds transform utilities, then creates the main transforms library with source lists, additional header directories, generated dependencies, and public link libraries.

## Dependencies
Important linked libraries include `MLIRAnalysis`, `MLIRFunctionInterfaces`, `MLIRLoopLikeInterface`, `MLIRMemOpInterfaces`, `MLIRMemorySlotInterfaces`, `MLIRPass`, `MLIRRuntimeVerifiableOpInterface`, `MLIRSideEffectInterfaces`, `MLIRSupport`, `MLIRTransformUtils`, and `MLIRUBDialect`.

## Integration Points
This target is the build container for most generic MLIR transform passes. The generated pass declarations from `MLIRTransformsPassIncGen` are consumed by the listed source files.

## Risks
The source list and link list must stay synchronized; new transform files with new interface dependencies need CMake updates. Public link libraries propagate widely to downstream users of generic transforms.

## Test/build signals
The primary signal is successful generation and linkage of `MLIRTransforms`. Pass tests throughout MLIR indirectly validate that every listed source is compiled and registered correctly.
