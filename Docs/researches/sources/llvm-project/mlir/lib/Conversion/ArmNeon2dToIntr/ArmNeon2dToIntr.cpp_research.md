# Research: sources/llvm-project/mlir/lib/Conversion/ArmNeon2dToIntr/ArmNeon2dToIntr.cpp

## Purpose
This file implements a narrow conversion from Arm Neon two-dimensional dot-product ops to intrinsic-shaped one-dimensional Arm Neon ops.

## Important APIs/data structures
The public API is `populateConvertArmNeon2dToIntrPatterns`. The main pattern is `Sdot2dLoweringPattern`, an `OpRewritePattern<Sdot2dOp>`. It uses `arm_neon::Sdot2dOp`, `arm_neon::SdotOp`, `VectorType`, and `vector::ShapeCastOp`.

## Control Flow
The pattern computes a flattened one-dimensional vector length from the first dimension of operand `b` times `Sdot2dOp::kReductionSize`. It shape-casts operands `b` and `c` to the flattened vector type, creates `arm_neon.sdot` with the original accumulator/result type and operand `a`, then replaces the 2D op with the new intrinsic-compatible op. The pass populates the pattern set and runs greedy rewriting.

## Dependencies
The file depends on ArmNeon dialect definitions, Vector dialect operations, MLIR pattern rewriting, pass infrastructure, greedy rewrite driver, and generated pass declarations.

## Integration Points
The pass `ConvertArmNeon2dToIntr` is intended to run before lowering Arm Neon intrinsics further. It bridges higher-level 2D Arm Neon ops to existing one-dimensional intrinsic forms expected by downstream lowering.

## Risks
The conversion assumes the operand shapes match `Sdot2dOp` expectations and uses shape casts rather than element reordering. If input layout semantics change, this direct flattening could become invalid. Only `Sdot2dOp` is handled.

## Test/build signals
Tests should verify that 2D `sdot` operands are flattened correctly, result types are preserved, and no unrelated Arm Neon ops are changed. Build success depends on ArmNeon and Vector dialect linkage.
