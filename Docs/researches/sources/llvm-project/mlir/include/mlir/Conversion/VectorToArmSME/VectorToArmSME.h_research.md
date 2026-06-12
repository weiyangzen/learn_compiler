# Research: sources/llvm-project/mlir/include/mlir/Conversion/VectorToArmSME/VectorToArmSME.h

## Purpose

`VectorToArmSME.h` declares the pass and pattern API for lowering Vector dialect operations to ArmSME operations that map to LLVM intrinsics.

## Important APIs and Data Structures

The generated declaration is selected with `GEN_PASS_DECL_CONVERTVECTORTOARMSMEPASS`. The public API is `populateVectorToArmSMEPatterns(RewritePatternSet &, MLIRContext &)`.

## Control Flow

Clients supply a rewrite pattern set and MLIR context, populate ArmSME-specific vector lowering patterns, and apply them through the generated pass or a custom conversion pipeline.

## Dependencies

The header includes `mlir/IR/PatternMatch.h` and generated declarations. Semantic dependencies include Vector, ArmSME, ArmSVE, MLIR context, and pattern matching.

## Integration Points

This conversion is an architecture-specific lowering path before ArmSME-to-LLVM or related backend lowerings.

## Risks

ArmSME lowering must respect scalable vector and tile semantics. Incorrect pattern selection can produce ArmSME IR unsupported by later lowering or target hardware.

## Test and Build Signals

Build signals include generated pass declaration and pattern API compilation. Test signals include vector operations converting to ArmSME/ArmSVE dialect constructs and subsequent Arm-specific lowering accepting the results.
