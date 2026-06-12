# Research: sources/llvm-project/mlir/lib/Conversion/VectorToSCF/CMakeLists.txt

## Purpose

This CMake file declares the `MLIRVectorToSCF` conversion library. The library builds the implementation that lowers Vector dialect operations, especially transfer-style operations, toward SCF, MemRef, Arith, and lower-level Vector forms.

## Important APIs/data structures

- `add_mlir_conversion_library(MLIRVectorToSCF ...)`: defines the conversion library target.
- Source file: `VectorToSCF.cpp`.
- `ADDITIONAL_HEADER_DIRS`: points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Conversion/VectorToSCF`.
- `LINK_LIBS PUBLIC`: exposes required dialect and transform dependencies.

## Control Flow

CMake compiles `VectorToSCF.cpp` into the `MLIRVectorToSCF` target and links the target against Arith, MemRef, generic Transforms, Vector dialect, and Vector transforms.

## Dependencies

The target links:

- `MLIRArithDialect`
- `MLIRMemRefDialect`
- `MLIRTransforms`
- `MLIRVectorDialect`
- `MLIRVectorTransforms`

These dependencies match the expected lowering domain from vector operations into loops, arithmetic, memory operations, and vector helper rewrites.

## Integration Points

This build target supplies the Vector-to-SCF conversion library used before lower-level conversions such as Vector-to-LLVM, where high-rank transfers are expected to have been lowered. Consumers include pass pipelines that need to progressively lower Vector dialect operations before final dialect conversion.

## Risks

- If `VectorToSCF.cpp` starts using additional dialects, this file must be updated with new link libraries.
- Missing Vector transform linkage would affect helper patterns that are typically shared with vector lowering pipelines.
- This CMake file does not expose pass-generation dependencies; any generated pass use must be handled elsewhere if added later.

## Test/build signals

Successful build of `MLIRVectorToSCF` validates that the source compiles with the listed dialect and transform libraries. Pipeline tests that lower high-rank vector transfers before Vector-to-LLVM are useful integration signals for this target.
