# Research: sources/llvm-project/mlir/lib/Conversion/VectorToArmSME/CMakeLists.txt

## Purpose

This CMake file declares the `MLIRVectorToArmSME` conversion library. The library compiles the Vector-to-ArmSME lowering implementation and its pass wrapper.

## Important APIs/data structures

- `add_mlir_conversion_library(MLIRVectorToArmSME ...)`: defines the conversion library target.
- Source files: `VectorToArmSME.cpp` and `VectorToArmSMEPass.cpp`.
- `ADDITIONAL_HEADER_DIRS`: points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Conversion/VectorToArmSME`.
- `DEPENDS`: includes `MLIRConversionPassIncGen` so generated pass declarations are available.
- `LINK_LIBS PUBLIC`: exposes dialect and conversion dependencies to consumers of the target.

## Control Flow

CMake collects the two source files into one conversion library. The build first ensures generated conversion pass headers exist, then compiles the pattern implementation and pass implementation, and finally links the ArmSME, ArmSVE, and LLVM common conversion libraries.

## Dependencies

The target links:

- `MLIRArmSMEDialect`
- `MLIRArmSVEDialect`
- `MLIRLLVMCommonConversion`

It also depends on generated pass include files through `MLIRConversionPassIncGen`.

## Integration Points

The target is the build-system integration point for users that need Vector-to-ArmSME conversion patterns or the pass. Its public link libraries make ArmSME and ArmSVE dialect definitions available to downstream conversion and pass targets.

## Risks

- Missing generated pass dependency would break inclusion of `mlir/Conversion/Passes.h.inc` in the pass implementation.
- If new patterns start using additional dialects, this target must add the corresponding link libraries or downstream builds may fail.
- Since both pattern and pass implementations are in one library, consumers get both pieces together.

## Test/build signals

A successful build of `MLIRVectorToArmSME` validates that the pass include generation, dialect headers, and public link libraries are sufficient. Tests that instantiate the pass or call `populateVectorToArmSMEPatterns` exercise this target indirectly.
