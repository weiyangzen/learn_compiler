# Research: sources/llvm-project/mlir/lib/Dialect/ArmSVE/Transforms/LowerContractToSVEPatterns.cpp

## Purpose

`LowerContractToSVEPatterns.cpp` lowers selected `vector.contract` matrix multiply-accumulate operations to ArmSVE operations that map to FEAT_I8MM and FEAT_BF16 instructions. It targets signed, unsigned, and mixed i8-to-i32 MMLA forms and bf16-to-f32 BFMMLA forms.

## Important APIs/data structures

- `populateLowerContractionToSVEI8MMPatterns(RewritePatternSet &)` registers the i8 pattern.
- `populateLowerContractionToSVEBFMMLAPatterns(RewritePatternSet &)` registers the bf16 pattern.
- `getExtOperand<arith::ExtSIOp/arith::ExtUIOp>` detects explicit or implicit i8-to-i32 extension operands.
- `VectorContractRewriter` encapsulates shared matching and lowering state: selected `MMLA` kind, operand swap flag, logical `m`, `n`, and `k` dimensions, and LHS/RHS/ACC values.
- `VectorContractRewriterI8MM` selects `SmmlaOp`, `UmmlaOp`, or `UsmmlaOp` based on sign/zero extension combinations.
- `VectorContractRewriterBfloat` selects `BfmmlaOp` for bf16 input and f32 output.
- `LowerContractionToSVEI8MMPattern` and `LowerContractionToSVEBFMMLAPattern` replace matched contractions with rewritten vector IR and ArmSVE ops.

## Control Flow

Matching first validates that the contraction represents matrix multiplication: two parallel iterators, one reduction iterator, specific indexing maps for transposed RHS, and additive combining. The i8 path then requires fixed LHS `Mx8`, scalable RHS `[N]x8`, even `M` and `N`, and i32 output; it identifies signed/unsigned extensions and uses operand swapping to emulate the missing signed-by-unsigned instruction form. The bf16 path requires fixed LHS `Mx4`, scalable RHS `[N]x4`, even `M` and `N`, bf16 inputs, and f32 output.

Lowering extracts fixed LHS row pairs, shuffles and inserts them into scalable vectors, replicates them with `arm_sve.dupq_lane`, shape-casts RHS to a flat scalable vector, extracts RHS subtile vectors, packs accumulator row pairs into 2x2 subtiles, emits the selected ArmSVE MMLA op for each subtile, and unpacks/deinterleaves the results into the original result vector shape.

## Dependencies

The file depends on Arith, ArmSVE IR and transform declarations, Func, UB poison ops, Vector dialect ops, affine maps, pattern matching, and C++ numeric utilities.

## Integration Points

These are pattern-population utilities rather than standalone passes. They are used by ArmSVE transform ops and can be included in pass pipelines that want to lower vector contractions to ArmSVE instruction-level operations before LLVM export.

## Risks

The patterns intentionally match narrow shapes and maps. They assume the RHS is pre-transposed and only support additive matrix multiply forms. Integer lowering depends on recognizing sign/zero extension and implicit sign extension exactly. Operand swapping for mixed signedness changes accumulator/result packing behavior, so regressions can silently transpose 2x2 subtiles. The lowering emits many vector extract/insert/bitcast/interleave operations whose types must remain consistent with scalable dimensions.

## Test/build signals

Build signals include successful linking with ArmSVE, UB, Vector, and Arith dialects. Test signals include positive cases for `smmla`, `ummla`, `usmmla`, swapped mixed signedness, and `bfmmla`; negative cases for non-matching maps, non-add combining kind, wrong K dimension, odd M/N, wrong output element type, and missing i8 extension sources.
