# Research: sources/llvm-project/mlir/lib/Dialect/ArmSME/Transforms/OuterProductFusion.cpp

## Purpose
This file implements rewrites that fuse chains of `arm_sme.outerproduct` operations into 2-way or 4-way widening ArmSME outer-product operations. It also rewrites vector extracts of Arith extensions to expose fusion opportunities.

## Important APIs/data structures
Key patterns are `OuterProductFusion2Way`, `OuterProductFusion4Way`, `SwapVectorExtractOfArithExtend`, and `SwapVectorScalableExtractOfArithExtend`. Helpers include `isCompatible` and `populateOuterProductFusionPatterns`. Fused ops include `FMopa2Way`, `SMopa2Way`, `UMopa2Way`, `FMops2Way`, integer 4-way signed/unsigned/mixed variants, and their subtract forms.

## Control Flow
The 2-way pattern matches an outer product whose accumulator is a single-use previous outer product, checks matching combining kind and masking, validates supported extension and vector types, interleaves original pre-extension operands and masks, then replaces the second op with the appropriate fused op. The 4-way pattern walks back three accumulator links, enforces single-use and consistent kind/masking, validates supported i8/i16 input and i32/i64 result forms, interleaves inputs in the required order, and emits the matching 4-way op. Extract-swap patterns move `vector.extract` or `vector.scalable.extract` before `arith.extsi`, `arith.extui`, or `arith.extf`.

## Dependencies
Dependencies include ArmSME IR/transforms, Func IR, pattern matching, greedy rewrite driver, and LLVM TypeSwitch.

## Integration Points
`OuterProductFusionPass` applies these patterns greedily. The high-benefit extract-swap patterns run before fusion to normalize IR into the expected shape.

## Risks
Fusion requires strict single-use accumulator chains, matching masks, exact extension provenance, and exact scalable vector shapes. The 4-way masking mismatch path reports the combining-kind failure string in one branch, which may make diagnostics less precise.

## Test/build signals
Built in `MLIRArmSMETransforms`. Tests should cover 2-way and 4-way add/sub fusion, float and signed/unsigned/mixed integer variants, mask packing, single-use rejection, unsupported shape rejection, and extract-before-extend normalization.
