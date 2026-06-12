# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorShuffle.cpp

## Purpose
This file lowers complex `vector.shuffle` cases where the two input vectors have different sizes by promoting the smaller input and remapping the shuffle mask.

## Important APIs/data structures
The main pattern is `MixedSizeInputShuffleOpRewrite`, registered by `populateVectorShuffleLoweringPatterns`. It uses `arith::ConstantOp`, `vector::ShuffleOp`, and vector type/element-count inspection to construct promoted vectors and adjusted masks.

## Control Flow
The pattern identifies whether either shuffle input must be promoted to a vector size compatible with the other input and the result mask. It creates a promoted input value, preserves the unpromoted input, adjusts mask indices when `v1` is promoted so references to `v2` account for the new first-input size, and replaces the original op with a same-size-input shuffle.

## Dependencies
Dependencies include Arith, Vector IR, Vector lowering declarations, and pattern rewriting.

## Integration Points
This pattern prepares shuffles for backends and conversions that expect simpler same-sized vector inputs. It composes with interleave/deinterleave lowering and to/from-elements shuffle-tree generation, both of which may produce `vector.shuffle`.

## Risks
Mask remapping is the central correctness risk, especially when promoting the first input because all second-input indices are offset by the first input's new element count. The pattern must preserve poison mask entries and not change result element order.

## Test/build signals
Tests should cover promoting the first input, promoting the second input, preserving already-compatible shuffles, poison mask entries, and masks that reference elements from both operands.
