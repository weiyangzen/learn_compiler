# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/VCIX/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRVCIXToLLVMIRTranslation` library for exporting the VCIX dialect to LLVM IR.

## Important APIs/data structures

- `add_mlir_translation_library(MLIRVCIXToLLVMIRTranslation ...)` declares the target.
- `VCIXToLLVMIRTranslation.cpp` is the implementation source.
- `DEPENDS MLIRVCIXConversionsIncGen` ensures generated conversion code is available.

## Control Flow

CMake configures the library, adds the generated conversion dependency, links LLVM `Core`, and exposes MLIR IR, LLVM dialect, VCIX dialect, support, and target export libraries.

## Dependencies

The public MLIR dependencies are `MLIRIR`, `MLIRLLVMDialect`, `MLIRVCIXDialect`, `MLIRSupport`, and `MLIRTargetLLVMIRExport`. Generated TableGen output is required because the implementation includes `VCIXConversions.inc`.

## Integration Points

Downstream translation tools link this target to register VCIX export support. The generated conversion dependency connects dialect operation definitions to LLVM intrinsic emission logic in the implementation.

## Risks

Generated include naming or dependency changes will break compilation. If helper code expands to use additional LLVM libraries beyond `Core`, the link components must be updated.

## Test/build signals

Build validation requires `MLIRVCIXConversionsIncGen` to run before compiling the target. Functional tests should cover VCIX intrinsic conversion, fixed and scalable vector VL handling, and xlen inference from opcode attributes.
