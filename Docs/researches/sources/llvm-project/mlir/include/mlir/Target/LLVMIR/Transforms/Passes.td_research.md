# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/Transforms/Passes.td

## Purpose
Defines LLVMIR target transform passes in TableGen.

## Important APIs/Data Structures
Declares `LLVMTargetToDataLayout` (`llvm-target-to-data-layout`) with dependent dialect `mlir::DLTIDialect` and option `initializeLLVMTargets`; declares `LLVMTargetToTargetFeatures` (`llvm-target-to-target-features`) with the same initialization option.

## Control Flow
TableGen reads these definitions to generate pass declarations, option fields, registration code, and docs. Runtime pass implementations use attached `TargetAttrInterface` attributes to derive data layouts or complete target features.

## Dependencies
Depends on `mlir/Pass/PassBase.td` and generated pass infrastructure. Implementation depends on LLVM target utilities and DLTI/LLVM target attributes.

## Integration Points
Integrated into target-aware pipelines that infer DLTI data layouts or normalize LLVM target feature lists from backend target machines.

## Risks
LLVM target initialization can be expensive or unavailable depending on build configuration. Incorrect target attributes lead to pass failure or inaccurate data layout/features.

## Test/Build Signals
Signals include generated `Passes.h.inc`, pass documentation, command-line pass tests, and lit tests checking derived data layout and target feature attributes.
