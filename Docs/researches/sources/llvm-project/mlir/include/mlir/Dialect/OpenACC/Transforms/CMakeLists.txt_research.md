# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/Transforms/CMakeLists.txt

## Purpose
This `CMakeLists.txt` defines TableGen build rules for OpenACC transform pass declarations, C API pass declarations/implementations, and generated pass documentation.

## Important APIs/Data Structures
- `LLVM_TARGET_DEFINITIONS Passes.td` selects the TableGen source file.
- `mlir_tablegen(Passes.h.inc -gen-pass-decls -name OpenACC)` emits C++ pass declarations.
- `mlir_tablegen(Passes.capi.h.inc -gen-pass-capi-header --prefix OpenACC)` emits C API headers.
- `mlir_tablegen(Passes.capi.cpp.inc -gen-pass-capi-impl --prefix OpenACC)` emits C API implementations.
- `add_mlir_dialect_tablegen_target(MLIROpenACCPassIncGen)` creates the generated include target.
- `add_mlir_doc(Passes OpenACCPasses ./ -gen-pass-doc)` builds pass documentation.

## Control Flow
CMake configures `Passes.td` as the TableGen input, runs MLIR TableGen with several backends, groups the generated files under `MLIROpenACCPassIncGen`, and registers documentation generation for OpenACC passes.

## Dependencies
The file depends on MLIR CMake macros and the sibling `Passes.td` file. `Passes.h` includes the generated `Passes.h.inc`, so libraries compiling pass declarations must depend on `MLIROpenACCPassIncGen`.

## Integration Points
OpenACC transform libraries and tools get pass declarations and registration APIs through the generated headers. The C API output exposes the same pass registrations to C consumers.

## Risks
If new passes are added to `Passes.td` without keeping this target wired into dependent libraries, builds can fail with missing generated includes. Changing the TableGen target name or prefix affects downstream CMake dependencies and C API symbol names.

## Test/Build Signals
The signal is a successful CMake build of `MLIROpenACCPassIncGen` and consumers including `Passes.h`. Documentation generation should also produce `OpenACCPasses` output without TableGen errors.
