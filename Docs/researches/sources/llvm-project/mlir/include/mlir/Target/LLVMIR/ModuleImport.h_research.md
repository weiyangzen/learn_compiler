# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/ModuleImport.h

## Purpose
Declares the stateful implementation class that imports an LLVM IR module into an MLIR LLVM dialect module.

## Important APIs/Data Structures
`LLVM::ModuleImport` owns the target `ModuleOp`, source `llvm::Module`, `OpBuilder`, type/debug/loop importers, import-interface dispatcher, mappings for values, blocks, no-result ops, globals/comdats/metadata, and options for warnings/intrinsics. Public APIs convert functions, globals, aliases, ifuncs, comdats, data layout, target triple, module asm, metadata, values, constants, attributes, debug locations, instructions, and intrinsic arguments.

## Control Flow
Import initializes dialect interfaces, converts module-level properties and globals, processes each function by mapping blocks/arguments, converts instructions in order, handles constants at entry insertion points, then post-processes debug intrinsics/records and metadata mappings.

## Dependencies
Depends on LLVM dialect, builtin ops, import interfaces, type translation from LLVM, LLVM IR classes, debug metadata, dominance, and many LLVM dialect attributes/interfaces.

## Integration Points
Integrated behind `translateLLVMIRToModule` and used by dialect import interfaces as a shared service for value/type/metadata conversion.

## Risks
Mapping APIs are write-once and assert on duplicate mappings, so ordering matters. Debug metadata, constants, PHI/block arguments, and unregistered intrinsic fallback are high-risk areas for semantic drift.

## Test/Build Signals
Signals include broad LLVM IR import tests, debug-info tests, intrinsic import tests, metadata conversion tests, constants/global tests, and round-trip import/export comparisons.
