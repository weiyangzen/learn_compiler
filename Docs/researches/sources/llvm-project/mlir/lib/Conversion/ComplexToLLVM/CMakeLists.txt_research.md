# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToLLVM/CMakeLists.txt

## Purpose
Defines the `MLIRComplexToLLVM` conversion library for lowering Complex dialect operations to the LLVM dialect.

## Important APIs/data structures
Uses `add_mlir_conversion_library` over `ComplexToLLVM.cpp`, exposes headers under `mlir/Conversion/ComplexToLLVM`, and depends on generated conversion pass definitions.

## Control Flow
The target registers the implementation source, generated pass dependency, LLVM `Core` component, and public link libraries needed by the conversion patterns.

## Dependencies
Links Arith fast-math attribute conversion, shared complex division conversion, Complex dialect, LLVM common conversion, LLVMDialect, and Transforms.

## Integration Points
Consumed by standalone Complex-to-LLVM passes and the generic Convert-to-LLVM interface path.

## Risks
The target relies on the shared division library and LLVM common conversion helpers; missing either produces link or runtime pass failures.

## Test/build signals
Build the `MLIRComplexToLLVM` target and run conversion tests checking complex struct construction/extraction, arithmetic lowering, fast-math propagation, and generic convert-to-LLVM integration.
