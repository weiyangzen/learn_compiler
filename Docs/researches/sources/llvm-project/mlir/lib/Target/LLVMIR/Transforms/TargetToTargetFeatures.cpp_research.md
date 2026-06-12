# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Transforms/TargetToTargetFeatures.cpp

## Purpose
This file implements a pass that expands an LLVM target attribute into an explicit `LLVM::TargetFeaturesAttr` based on the enabled processor features reported by LLVM's target backend.

## Important APIs/data structures
- `TargetToTargetFeaturesPass` derives from the generated `LLVMTargetToTargetFeaturesBase` pass class.
- The pass requires an `LLVM::TargetAttr` at `LLVM::LLVMDialect::getTargetAttrName()`.
- `LLVM::detail::initializeBackendsOnce()` optionally initializes backends.
- `LLVM::detail::getTargetMachine(targetAttr)` constructs the target machine.
- `llvm::MCSubtargetInfo::getEnabledProcessorFeatures()` returns enabled features as `SubtargetFeatureKV` records.
- The pass prefixes each feature key with `+`, builds an `LLVM::TargetFeaturesAttr`, and creates a replacement `LLVM::TargetAttr` with the same triple and chip but expanded features.

## Control Flow
`runOnOperation` validates that the operation has an `LLVM::TargetAttr`, creates a target machine, obtains subtarget info, maps enabled feature keys to `+feature` strings, builds a full target-features attribute, constructs a new target attribute, and stores it back on the operation. Errors for missing attributes or failed target-machine creation cause pass failure.

## Dependencies
The implementation depends on generated pass declarations, `TargetUtils.h`, LLVM dialect target attributes, DLTI/import headers, `llvm::SmallVectorExtras`, and `llvm::MCSubtargetInfo`.

## Integration Points
The pass normalizes target attributes before export or target-specific lowering by making backend-derived features explicit in MLIR. It is built into `MLIRTargetLLVMIRTransforms` and shares backend lookup logic with `TargetToDataLayout.cpp`.

## Risks
This pass specifically requires concrete `LLVM::TargetAttr`, not merely `TargetAttrInterface`, because it reconstructs the attribute with `TargetFeaturesAttr`. Feature order and names come directly from LLVM backend metadata. Existing negative or user-specified features may be replaced by the enabled feature list from the target machine, so pass placement matters.

## Test/build signals
Tests should verify missing-attribute failure, failed target-machine lookup, and successful expansion to `+`-prefixed feature strings for a known triple/chip. Build signals include successful linkage to LLVM MC subtarget and target registry components.
