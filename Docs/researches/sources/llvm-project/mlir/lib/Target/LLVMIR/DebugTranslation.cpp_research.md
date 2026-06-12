# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/DebugTranslation.cpp

## Purpose
Exports MLIR LLVM dialect debug attributes and locations to LLVM IR debug metadata.

## Important APIs/data structures
`DebugTranslation`, `addModuleFlagsIfNotPresent`, `translate(LLVMFuncOp, llvm::Function &)`, `translateLoc`, `translateExpression`, `translateGlobalVariableExpression`, `translate(DINodeAttr)`, `translateRecursive`, and many `translateImpl` overloads.

## Control Flow
Construction enables debug emission only if the MLIR module contains non-unknown locations. Translation adds module flags, attaches function subprograms from fused locations, dispatches debug attrs to LLVM metadata nodes, resolves recursive attrs via temporary nodes, caches locations/nodes, and converts MLIR location forms into `DILocation` chains.

## Dependencies
Depends on MLIR LLVM debug attributes, LLVM metadata/DIBuilder/module APIs, LLVM path utilities, and target triples for CodeView module flags.

## Integration Points
Used by LLVMIR export/module translation to preserve MLIR debug metadata when producing LLVM modules for textual export or target compilation.

## Risks
Unknown locations disable or omit metadata. Some MLIR location forms need valid scopes or become unrepresentable. Recursive temporary replacement and distinct ID reuse are correctness-critical.

## Test/build signals
Tests should cover function subprogram attachment, module flag insertion, recursive debug types, call-site/fused/name/opaque locations, Windows CodeView flags, file path normalization, and expression/global-variable expression export.
