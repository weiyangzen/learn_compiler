# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/Import.h

## Purpose
Declares the top-level LLVM IR-to-MLIR import entry points, including module and data-layout translation.

## Important APIs/Data Structures
`translateLLVMIRToModule(std::unique_ptr<llvm::Module>, MLIRContext *, bool emitExpensiveWarnings, bool dropDICompositeTypeElements, bool loadAllDialects, bool preferUnregisteredIntrinsics, bool importStructsAsLiterals)` returns an owning MLIR `ModuleOp`. `translateDataLayout(const llvm::DataLayout &, MLIRContext *)` returns a DLTI data layout spec.

## Control Flow
Import takes ownership of an LLVM module, optionally loads dialects, initializes import interfaces, converts module metadata/data layout/triple, globals, aliases, ifuncs, and functions, and reports diagnostics through the MLIR context on failure.

## Dependencies
Depends on MLIR owning op refs, MLIR context/module forward declarations, and LLVM module/data-layout forward declarations. Implementation depends on `ModuleImport` and dialect import interfaces.

## Integration Points
Integrated by `mlir-translate`, LLVM IR ingestion pipelines, and tests that import LLVM bitcode/text into the LLVM dialect plus supported dialect-specific intrinsics.

## Risks
Options can trade fidelity for performance: dropping DICompositeType elements avoids expensive debug traversal, and preferring unregistered intrinsics changes the operation shape consumers see.

## Test/Build Signals
Signals include LLVM IR import tests, data-layout translation tests, debug-info stress tests, and downstream passes consuming imported modules.
