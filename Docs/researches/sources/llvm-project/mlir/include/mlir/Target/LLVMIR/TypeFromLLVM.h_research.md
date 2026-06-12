# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/TypeFromLLVM.h

## Purpose
Declares a stateful translator from LLVM IR types to MLIR LLVM dialect types.

## Important APIs/Data Structures
`LLVM::TypeFromLLVMIRTranslator` owns a private implementation and exposes a constructor taking `MLIRContext &` plus `importStructsAsLiterals`, destructor, and `Type translateType(llvm::Type *)`.

## Control Flow
During import, callers reuse one translator so identified LLVM structs and recursive/named types keep stable MLIR representations across the module.

## Dependencies
Depends on LLVM `Type`, MLIR `Type`/`MLIRContext`, and a private implementation class hidden behind `unique_ptr`.

## Integration Points
Integrated by `ModuleImport` for every LLVM value, function, global, and metadata type conversion.

## Risks
Named/literal struct handling is high-risk for recursive types and round-tripping. The `importStructsAsLiterals` option intentionally changes type identity semantics.

## Test/Build Signals
Signals include LLVM IR import tests for primitive, pointer, vector, array, function, literal struct, named struct, recursive struct, and opaque struct types.
