# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/LLVMImportInterface.h

## Purpose
Declares the runtime dispatcher over registered LLVM import dialect interfaces.

## Important APIs/Data Structures
`LLVMImportInterface` derives from `DialectInterfaceCollection<LLVMImportDialectInterface>`. It exposes `initializeImport(llvm::LLVMContext &)`, `convertIntrinsic`, `convertInstruction`, and `setMetadataAttrs`. It stores dispatch maps from LLVM intrinsic/instruction/metadata IDs to interface pointers.

## Control Flow
Initialization queries each registered interface for supported IDs and populates dispatch tables, rejecting conflicts. During import, `ModuleImport` calls into this collection to translate intrinsics, generic instructions, and metadata attributes.

## Dependencies
Depends on LLVM dialect, MLIR builders/attributes/diagnostics/dialect interface support, LLVM instruction classes, and the generated import interface include.

## Integration Points
Integrated directly into `ModuleImport`, allowing non-core dialects to extend LLVM IR import without hard dependencies in the main importer.

## Risks
Duplicate support registration, missing registrations, and metadata-kind ID mismatch can cause failures or fallback behavior. Diagnostics must distinguish unsupported LLVM IR from conflicting interface claims.

## Test/Build Signals
Signals include initialization tests for conflict detection, intrinsic/instruction import tests, metadata attribute import tests, and successful inclusion of generated `.h.inc`.
