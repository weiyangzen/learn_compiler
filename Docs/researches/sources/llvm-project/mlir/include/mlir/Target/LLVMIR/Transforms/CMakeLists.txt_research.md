# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/Transforms/CMakeLists.txt

## Purpose
Configures generated declarations and documentation for LLVMIR target transform passes.

## Important APIs/Data Structures
Sets `LLVM_TARGET_DEFINITIONS` to `Passes.td`, runs `mlir_tablegen(Passes.h.inc -gen-pass-decls -name TargetLLVMIRTransforms)`, creates `MLIRTargetLLVMIRTransformsIncGen`, and emits pass docs with `add_mlir_doc`.

## Control Flow
CMake invokes TableGen to produce pass declaration/registration include files and documentation from `Passes.td` before transform libraries include `Passes.h`.

## Dependencies
Depends on MLIR CMake pass-generation macros and `Passes.td`.

## Integration Points
Integrated by `Passes.h` and build targets for the LLVMIR target transform pass library.

## Risks
If the generated include target is missing as a dependency, parallel builds can fail. Pass names/options in `.td` must remain synchronized with implementation constructors.

## Test/Build Signals
Signals include generation of `Passes.h.inc`, generated docs, and compilation of the transform pass registration library.
