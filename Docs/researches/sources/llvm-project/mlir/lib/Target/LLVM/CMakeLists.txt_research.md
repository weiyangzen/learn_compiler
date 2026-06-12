# Research: sources/llvm-project/mlir/lib/Target/LLVM/CMakeLists.txt

## Purpose
Builds the MLIR LLVM target support libraries for generic module-to-object flow and the NVVM, ROCDL, and XeVM GPU target attribute implementations.

## Important APIs/data structures
Defines `MLIRTargetLLVM`, `MLIRNVVMTarget`, `MLIRROCDLTarget`, `MLIRXeVMTarget`, optional `MLIRNVVMLibdevice`, and helper CMake function `embed_binary_to_src`.

## Control Flow
The file creates the base LLVM target library, conditionally wires backend-specific LLVM components, configures CUDA/ROCm/ocloc discovery, embeds libdevice when requested, and sets compile definitions consumed by target source files.

## Dependencies
Depends on LLVM targets selected in `LLVM_TARGETS_TO_BUILD`, CUDA Toolkit discovery for NVPTX paths/libraries, ROCm path configuration, and optional `ocloc` discovery for XeVM native binary compilation.

## Integration Points
The compile definitions `__DEFAULT_CUDATOOLKIT_PATH__`, `MLIR_NVVM_EMBED_LIBDEVICE`, `__DEFAULT_ROCM_PATH__`, and `MLIR_XEVM_OCLOC_LIB_AVAILABLE` directly select code paths in the listed target serializers.

## Risks
Backend availability is highly configuration dependent. Missing CUDA static libraries, absent libdevice, missing AMDGPU/SPIRV/NVPTX targets, or dynamic LLVM dylib builds can disable or hard-fail pieces of the target stack.

## Test/build signals
CMake configure output is important: CUDA toolkit path, ROCm fallback path, `ocloc` availability, and fatal errors for requested static CUDA libraries. Build should compile object libraries under different target sets.
