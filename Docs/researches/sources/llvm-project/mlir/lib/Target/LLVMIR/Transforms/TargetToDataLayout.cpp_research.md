# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Transforms/TargetToDataLayout.cpp

## Purpose
This file implements a pass that derives an MLIR DLTI data layout specification from an LLVM target attribute attached to an operation. It bridges an LLVM target backend's `llvm::DataLayout` into MLIR's `DataLayoutSpecInterface` and stores it under the DLTI data layout attribute name.

## Important APIs/data structures
- `TargetToDataLayoutPass` derives from the generated `LLVMTargetToDataLayoutBase` pass class.
- The pass reads `LLVM::LLVMDialect::getTargetAttrName()` and expects an attribute implementing `LLVM::TargetAttrInterface`.
- `LLVM::detail::initializeBackendsOnce()` optionally initializes LLVM targets when the pass option asks for it.
- `LLVM::detail::getDataLayout(targetAttr)` constructs an LLVM data layout through target-machine utilities.
- `mlir::translateDataLayout(dataLayout.value(), &getContext())` converts the LLVM layout into a DLTI spec.
- Existing `DLTIDialect::kDataLayoutAttrName` data layout specs are combined with the derived spec via `combineWith`.

## Control Flow
`runOnOperation` fetches the current operation, optionally initializes LLVM targets, checks for a target attribute, asks `TargetUtils` for an LLVM data layout, translates it to MLIR DLTI form, merges it with any existing data layout spec on the operation, and writes the result back. Missing target attributes or failed target-machine/data-layout construction emit errors and signal pass failure.

## Dependencies
The pass depends on generated LLVMIR transform pass declarations, `TargetUtils.h`, DLTI dialect attributes, LLVM dialect target attributes, and LLVM IR import support for data-layout translation.

## Integration Points
This pass is part of `MLIRTargetLLVMIRTransforms` and is intended to run on operations that carry LLVM target attributes before LLVM export or other layout-sensitive lowering. It shares target-machine creation code with the target-features pass through `TargetUtils.cpp`.

## Risks
The pass requires a `TargetAttrInterface` at the exact LLVM dialect target attribute key; otherwise it fails. Backend initialization must happen before lookup unless the embedding tool has already registered targets. Combining an existing layout spec with the target-derived one can expose conflicts or precedence issues depending on DLTI `combineWith` semantics.

## Test/build signals
Useful tests should cover missing target attributes, unknown triples, successful layout derivation for a known target, and preservation/combination of pre-existing DLTI layout specs. Build failures usually point at generated pass includes, DLTI, LLVM dialect, or `translateDataLayout` linkage.
