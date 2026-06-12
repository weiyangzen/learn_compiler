# Research: sources/llvm-project/mlir/lib/Dialect/OpenMP/Transforms/CMakeLists.txt

## Purpose

This CMake file defines the `MLIROpenMPTransforms` dialect library. It groups the OpenMP transformation pass implementations that operate on OpenMP dialect IR: declare-target propagation, offload privatization preparation, and stack-to-shared-memory rewriting.

## Important APIs and data structures

- `add_mlir_dialect_library(MLIROpenMPTransforms ...)` creates the build target.
- Sources are `MarkDeclareTarget.cpp`, `OpenMPOffloadPrivatizationPrepare.cpp`, and `StackToShared.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at the OpenMP include directory so generated and public pass headers are available.
- `DEPENDS` includes OpenMP generated operation/interface/type/pass targets such as `omp_gen`, `MLIROpenMPPassIncGen`, and OpenMP op/interface incgen targets.
- `LINK_LIBS PUBLIC` exposes required MLIR libraries to dependents.

## Control flow

CMake configures this target by collecting the three transform sources, ensuring generated headers are built first, and linking the required MLIR component libraries. There is no runtime control flow in the file, but its dependency order controls whether pass definitions and generated dialect classes are available before compiling the transform sources.

## Dependencies

The transform library links against `MLIRFunctionInterfaces`, `MLIRIR`, `MLIRLLVMDialect`, `MLIROpenACCMPCommon`, `MLIROpenMPDialect`, `MLIROpenMPUtils`, `MLIRPass`, `MLIRSupport`, and `MLIRTransforms`. These dependencies match the transform sources' needs: pass infrastructure, OpenMP IR APIs, LLVM dialect allocation/call operations, common OpenACC/OpenMP utilities, and shared OpenMP utility predicates.

## Integration points

This target is the build-level integration point that makes OpenMP transform passes available to tools and higher-level MLIR libraries. The pass implementation files include generated pass declarations from `mlir/Dialect/OpenMP/Transforms/Passes.h.inc`, so the incgen dependency is required for successful builds.

## Risks

- Adding a transform source without updating this target would leave it unbuilt and unavailable.
- Missing generated dependencies can cause nondeterministic build failures in parallel builds.
- Missing public link libraries can compile locally through transitive includes but fail for downstream users that link this library directly.
- The target links `MLIROpenMPUtils`; transform code that moves helper logic between transforms and utils must keep this dependency in sync.

## Test/build signals

The primary signal is a successful build of `MLIROpenMPTransforms` and any tool that registers OpenMP passes. Pass pipeline tests using `mlir-opt` are indirect signals that this target exposes the pass objects and links all required dialect utilities.
