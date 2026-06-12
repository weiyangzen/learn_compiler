# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/SwapExtractSliceWithFillPatterns.cpp

## Purpose

This file registers a small rewrite that swaps `tensor.extract_slice` with a producer `linalg.fill`. The rewrite reduces fill footprint by filling only the extracted slice destination instead of filling the entire original tensor before slicing.

## Important APIs/data structures

- `populateSwapExtractSliceWithFillPatterns` registers `SwapExtractSliceOfFill`.
- `SwapExtractSliceOfFill` is an `OpRewritePattern<tensor::ExtractSliceOp>`.
- The rewrite uses `FillOp`, `tensor::ExtractSliceOp`, mixed offsets/sizes/strides, and pattern replacement.

## Control Flow

The pattern matches a `tensor.extract_slice` whose source is defined by a `linalg.fill`. It requires the fill to have exactly one use so moving the slice before the fill does not duplicate or alter other uses. It creates a new extract slice from the fill's output init tensor using the original slice parameters. It then replaces the original extract op with a new `linalg.fill` that uses the original fill input value and the sliced destination.

## Dependencies

The file depends on Linalg transform declarations and MLIR pattern rewriting. Through `Transforms.h`, it uses tensor and Linalg operation declarations needed for the pattern.

## Integration Points

The pattern can be included in canonicalization or tiling pipelines where extracting a sub-tensor of a filled tensor appears frequently. It is especially useful before bufferization or code generation because it narrows the amount of memory written by fill operations.

## Risks

The rewrite only applies when the fill has one use. If applied with multiple uses, it would either duplicate the fill or change semantics for remaining users. It assumes the fill output is a valid source for the same slice parameters. The transformation is narrow and will not optimize equivalent producer chains that hide the fill behind other ops.

## Test/build signals

Build signals include successful pattern registration and linkage with Linalg/tensor op definitions. Test signals should cover a successful extract-of-fill swap, rejection when fill has multiple uses, preservation of offsets/sizes/strides, result type preservation, and interaction with greedy canonicalization.
