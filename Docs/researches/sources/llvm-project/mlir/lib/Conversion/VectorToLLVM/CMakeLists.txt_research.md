# Research: sources/llvm-project/mlir/lib/Conversion/VectorToLLVM/CMakeLists.txt

## Purpose

This CMake file defines the Vector-to-LLVM conversion libraries. It separates the core conversion patterns in `MLIRVectorToLLVM` from the pass wrapper and architecture-specific legalization hooks in `MLIRVectorToLLVMPass`.

## Important APIs/data structures

- `add_mlir_conversion_library(MLIRVectorToLLVM ...)`: builds `ConvertVectorToLLVM.cpp`.
- `PARTIAL_SOURCES_INTENDED`: indicates the target intentionally contains only part of a logical source set.
- `DEPENDS MLIRConversionPassIncGen intrinsics_gen`: ensures generated pass declarations and LLVM intrinsic definitions are available.
- `add_mlir_conversion_library(MLIRVectorToLLVMPass ...)`: builds `ConvertVectorToLLVMPass.cpp`.
- `LINK_LIBS PUBLIC`: records the dialect, conversion, transform, target export, and architecture-specific dependencies.

## Control Flow

CMake first defines the core conversion target, linking LLVM Core and the common MLIR conversion dependencies. It then defines a second pass target that links against `MLIRVectorToLLVM` and architecture-specific ArmNeon, ArmSVE, and X86 dialect/transform libraries.

## Dependencies

`MLIRVectorToLLVM` links Arith attribute conversion, Arith dialect, LLVM common conversion, LLVM dialect, MemRef dialect, LLVM IR export, generic transforms, Vector dialect, and Vector transforms. `MLIRVectorToLLVMPass` links the core target plus ArmNeon, ArmSVE, and X86 dialect/transform libraries.

## Integration Points

The split lets callers use the core pattern population APIs without pulling in the pass-specific architecture legalization code. The pass target composes those core patterns with optional architecture-specific legalization selected by pass options.

## Risks

- The core target depends on `intrinsics_gen`; missing this dependency would affect generated LLVM intrinsic operation declarations.
- Adding new conversion patterns that emit additional dialects requires updating the appropriate target, not necessarily both.
- The architecture-specific pass target must stay in sync with pass options that enable ArmNeon, ArmSVE, X86, Arm i8mm, or BF16 rewrites.

## Test/build signals

Build success of both targets validates generated pass and intrinsic dependencies. Tests should cover direct use of `populateVectorToLLVMConversionPatterns`, the full conversion pass, and pass options that activate architecture-specific lowering/legalization.
