# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/TypeToLLVM.h

## Purpose
Declares a stateful translator from MLIR LLVM dialect types to LLVM IR types.

## Important APIs/Data Structures
`LLVM::TypeToLLVMIRTranslator` owns a private implementation and exposes `translateType(Type)` plus `getPreferredAlignment(Type, const llvm::DataLayout &)`.

## Control Flow
During export, callers reuse one translator so identified structs and recursive types are created once and reused. Alignment queries translate the type then ask LLVM `DataLayout`.

## Dependencies
Depends on LLVM context/data-layout/type forward declarations, MLIR type/context forward declarations, and a private implementation behind `unique_ptr`.

## Integration Points
Integrated by `ModuleTranslation` and helpers that need LLVM IR types for functions, globals, constants, instructions, and ABI-related alignment.

## Risks
Recursive/named structure translation and data-layout-sensitive alignment are subtle. The TODO notes alignment should eventually move to MLIR data-layout support.

## Test/Build Signals
Signals include LLVMIR export tests for structured types and alignment-sensitive operations, plus LLVM verifier success for generated modules.
