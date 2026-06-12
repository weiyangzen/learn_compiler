# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/LLVMImportDialectInterface.td

## Purpose
Defines the TableGen dialect interface contract for dialects that import LLVM IR intrinsics, instructions, and metadata into MLIR.

## Important APIs/Data Structures
`LLVMImportDialectInterface` methods are `convertIntrinsic`, `convertInstruction`, `setMetadataAttrs`, `getSupportedIntrinsics`, `getSupportedInstructions`, and `getSupportedMetadata`. Defaults fail conversion for operations and return empty supported sets.

## Control Flow
TableGen emits C++ interface declarations; dialect implementations publish supported LLVM IDs. `LLVMImportInterface` builds dispatch tables from those IDs and invokes the correct method during `ModuleImport`.

## Dependencies
Depends on `mlir/IR/Interfaces.td` and generated inclusion by `LLVMImportInterface.h`. Method signatures reference LLVM IR classes and `LLVM::ModuleImport`.

## Integration Points
Integrated by LLVM and NVVM import implementations and any dialect that wants to claim LLVM intrinsics/instructions/metadata during import.

## Risks
Duplicate support claims for the same intrinsic/instruction are errors during interface initialization. Metadata IDs may be context-specific, so stale lists can misdispatch.

## Test/Build Signals
Signals include successful TableGen generation of `LLVMImportDialectInterface.h.inc`, import-interface initialization tests, and dialect-specific LLVM IR import tests.
