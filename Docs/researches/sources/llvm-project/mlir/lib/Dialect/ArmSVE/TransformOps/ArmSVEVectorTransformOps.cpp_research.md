# Research: sources/llvm-project/mlir/lib/Dialect/ArmSVE/TransformOps/ArmSVEVectorTransformOps.cpp

## Purpose

`ArmSVEVectorTransformOps.cpp` implements ArmSVE-specific transform dialect operations for vector lowering patterns. These transform ops expose pattern population for lowering vector contractions to ArmSVE I8MM and BFMMLA operations and register the corresponding transform dialect extension.

## Important APIs/data structures

- `transform::ApplyArmSVELowerContractionToI8MMPatternsOp::populatePatterns` adds I8MM contraction-lowering patterns.
- `transform::ApplyArmSVELowerContractionToBFMMLAPatternsOp::populatePatterns` adds BF16/BFMMLA contraction-lowering patterns.
- `ArmSVEVectorTransformDialectExtension` declares the generated ArmSVE dialect and registers generated transform ops.
- `mlir::arm_sve::registerTransformDialectExtension(DialectRegistry &registry)` adds this extension to a registry.
- Generated transform op definitions are included from `ArmSVEVectorTransformOps.cpp.inc`.

## Control Flow

When a transform op is interpreted, its `populatePatterns` method forwards to the corresponding ArmSVE transform pattern population function. When the extension is registered, it declares `arm_sve::ArmSVEDialect` as generated dialect dependency and registers all generated transform ops through `GET_OP_LIST`.

## Dependencies

The file depends on ArmSVE transform op headers, ArmSVE IR, ArmSVE transform pattern declarations, and the Transform dialect. It also depends on generated transform op implementation includes.

## Integration Points

This file bridges transform dialect scripts and ArmSVE vector lowering patterns. Users can request ArmSVE I8MM or BFMMLA contraction lowering through transform ops instead of invoking pattern population manually in a pass.

## Risks

The transform ops are thin wrappers, so their correctness depends on the referenced pattern population functions. Registration must include all generated transform ops and declare the ArmSVE dialect, otherwise transform scripts can fail during parsing or application.

## Test/build signals

Build signals include successful generation of `MLIRArmSVEVectorTransformOpsIncGen` and linking against transform, ArmSVE dialect, and ArmSVE transforms libraries. Test signals include transform dialect tests that parse these ops and verify they populate I8MM/BFMMLA lowering patterns.
