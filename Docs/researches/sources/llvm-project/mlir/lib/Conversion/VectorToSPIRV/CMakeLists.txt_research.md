# Research: sources/llvm-project/mlir/lib/Conversion/VectorToSPIRV/CMakeLists.txt

## Purpose

This CMake file declares the `MLIRVectorToSPIRV` conversion library. It packages the Vector-to-SPIR-V conversion patterns and pass implementation into a linkable MLIR component.

## Important APIs/data structures

- `add_mlir_conversion_library(MLIRVectorToSPIRV ...)` is the defining build API.
- The library sources are `VectorToSPIRV.cpp` and `VectorToSPIRVPass.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at the public conversion include directory under `mlir/Conversion/VectorToSPIRV`.
- `DEPENDS` lists generated pass declarations and SPIR-V intrinsic generation through `MLIRConversionPassIncGen` and `intrinsics_gen`.
- `LINK_LIBS PUBLIC` exposes the dialect and conversion libraries needed by users of this conversion library.

## Control Flow

At configure time, this file contributes one MLIR conversion library target. At build time, CMake compiles the two implementation files, ensures generated pass and intrinsic artifacts are available first, and links the target with Arith, SPIR-V, SPIR-V conversion, Vector, Transform, and UB-to-SPIR-V libraries.

## Dependencies

The target links:

- `MLIRArithDialect`
- `MLIRSPIRVDialect`
- `MLIRSPIRVConversion`
- `MLIRVectorDialect`
- `MLIRTransforms`
- `MLIRUBToSPIRV`

The generated dependency on `intrinsics_gen` is important because the SPIR-V dialect and ops can depend on generated intrinsic definitions.

## Integration Points

This library is consumed by MLIR tools and pipelines that need to convert Vector dialect operations into SPIR-V dialect operations. The public header directory is aligned with includes used by `VectorToSPIRV.cpp` and `VectorToSPIRVPass.cpp`, and the library name is the component other CMake targets use when linking this conversion.

## Risks

- Removing `MLIRUBToSPIRV` would break the pass's UB-to-SPIR-V fallback patterns.
- Removing `MLIRSPIRVConversion` would break the type converter and conversion target dependencies.
- Omitting `intrinsics_gen` risks build-order failures for generated SPIR-V material.
- Since both patterns and pass live in the same library, downstream users get the full conversion pass dependency set even if they only need pattern population.

## Test/build signals

The primary build signal is successful construction of `MLIRVectorToSPIRV`. Test coverage should include pass registration and conversion tests that link this library into `mlir-opt` or equivalent MLIR test tools. Link errors around SPIR-V ops, UB conversion patterns, or generated pass declarations point back to this build target.
