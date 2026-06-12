# Research: sources/llvm-project/mlir/lib/Conversion/FuncToLLVM/CMakeLists.txt

## Purpose
Defines the `MLIRFuncToLLVM` conversion library for lowering Func dialect operations to the LLVM dialect.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with `FuncToLLVM.cpp`, exposes `mlir/Conversion/FuncToLLVM` headers, and depends on generated pass declarations plus `intrinsics_gen`.

## Control Flow
CMake registers the source, generated dependencies, LLVM `Core` component, and public MLIR libraries that Func-to-LLVM implementation requires.

## Dependencies
Links Analysis, ArithToLLVM, ControlFlowToLLVM, DataLayoutInterfaces, Func dialect, LLVM common conversion, LLVMDialect, and TransformUtils.

## Integration Points
The library bridges function-level IR into LLVM and composes with Arith and ControlFlow lowerings, which are linked directly for function body and terminator conversion support.

## Risks
The listed source file is not part of this work item, so this report covers only build wiring. Removing ControlFlowToLLVM or ArithToLLVM linkage would likely break composed lowering symbols used by Func-to-LLVM.

## Test/build signals
Build the `MLIRFuncToLLVM` target and run Func-to-LLVM conversion tests checking function signatures, calls, returns, data layout handling, and interaction with arith/control-flow conversions.
