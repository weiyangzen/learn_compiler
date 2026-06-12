# Research: sources/llvm-project/mlir/lib/CAPI/Interfaces/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRCAPIInterfaces` library for C API wrappers around selected MLIR interfaces.

## Important APIs/data structures
The key build API is `add_mlir_upstream_c_api_library`. The library contains `Interfaces.cpp` and publicly links `MLIRInferTypeOpInterface` and `MLIRSideEffectInterfaces`.

## Control Flow
CMake creates the C API library, compiles `Interfaces.cpp`, and links it against the interface libraries required by the exported functions. Public linkage makes the interface dependencies available to downstream libraries and tools using this C API target.

## Dependencies
The build depends on MLIR's infer-type operation interface and side-effect interface libraries. It also indirectly relies on core C API IR headers and libraries used by `Interfaces.cpp`.

## Integration Points
`MLIRCAPIInterfaces` extends the core `MLIRCAPIIR` layer with interface queries, type inference calls, speculatability callbacks, and memory-effect callbacks. It is a separate target so clients can link interface support only when needed.

## Risks
If `Interfaces.cpp` adds wrappers for more interfaces, this file must be updated with the corresponding MLIR libraries. Missing link dependencies can produce unresolved symbols or hidden transitive dependency assumptions.

## Test/build signals
The main signal is successful build and link of `MLIRCAPIInterfaces`. Interface-focused C API tests should also link this target explicitly and exercise infer-type, speculatability, and memory-effect paths.
