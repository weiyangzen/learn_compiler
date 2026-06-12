# Research: sources/llvm-project/mlir/include/mlir/ABI/ABITypeMapper.h

## Purpose
This header declares `ABITypeMapper`, which maps MLIR types into the `llvm::abi::Type` hierarchy used by LLVM's ABI lowering library. It provides a bridge between MLIR type/data-layout information and ABI classification machinery.

## Important APIs/Data Structures
`ABITypeMapper` owns a `llvm::BumpPtrAllocator` and `llvm::abi::TypeBuilder`. Its public API consists of a constructor taking `DataLayout`, `map(Type)`, and `getTypeBuilder`. Private helpers map integer, float, index, vector, memref, and none types.

## Control Flow
Callers construct a mapper with the relevant MLIR `DataLayout`, then call `map` for each MLIR type that needs ABI classification. The mapper dispatches by type kind and returns a pointer owned by the mapper's allocator, or `nullptr` when mapping is unsupported.

## Dependencies
It depends on MLIR built-in types, generic `Type`, `DataLayoutInterfaces`, and LLVM ABI type support from `llvm/ABI/Types.h` plus `llvm::BumpPtrAllocator`.

## Integration Points
This mapper feeds target ABI classifiers that operate on LLVM ABI library types. It integrates with `ABIRewriteContext` workflows by making MLIR function signatures understandable to dialect-agnostic ABI classification code.

## Risks
Returned `llvm::abi::Type` pointers are valid only for the mapper lifetime. Dialect-specific types rely on `DataLayoutTypeInterface`; missing or inaccurate data-layout information can produce incorrect ABI classification. Unsupported types return `nullptr`, which callers must handle.

## Test/Build Signals
Tests should map representative integer, float, index, vector, memref, and none types under known data layouts, verify unsupported-type handling, and ensure returned pointers remain valid for the mapper lifetime.
