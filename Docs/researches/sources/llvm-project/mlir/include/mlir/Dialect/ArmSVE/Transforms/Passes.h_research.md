# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSVE/Transforms/Passes.h

## Purpose
Declares public ArmSVE transform pass entry points and includes generated pass declarations/registration.

## Important APIs/Data Structures
`createLegalizeVectorStoragePass()` and `populateLegalizeVectorStoragePatterns(RewritePatternSet &patterns)` are manually declared. Generated declarations and registration are pulled from `Passes.h.inc`.

## Control Flow
Clients either construct the legalization pass or populate its rewrite patterns directly. Generated macros provide pass factory declarations and pass registration glue.

## Dependencies
It depends on MLIR pass infrastructure and rewrite pattern support, plus generated pass declarations from `Passes.td`.

## Integration Points
Used by pipelines that need to legalize ArmSVE vector storage before lowering or export.

## Risks
Pattern population and pass behavior must stay aligned. If generated pass names drift from manual factory declarations, users may see duplicate or missing constructors.

## Test/Build Signals
Compilation of ArmSVE transforms and command-line pass registration validate the header; rewrite tests for vector storage legalization validate behavior.
