# Research: sources/llvm-project/mlir/include/mlir/Interfaces/Utils/InferIntRangeCommon.h

## Purpose
This header declares reusable integer range inference utilities shared by dialects with similar arithmetic and index operations. It lets `arith` and `index` style operations share range logic without taking a direct dependency on either dialect's op definitions.

## Important APIs/Data Structures
- `InferRangeFn`, `InferIntegerValueRangeFn`, and `InferRangeWithOvfFlagsFn` abstract range transfer functions.
- `CmpMode` selects signed, unsigned, or combined index comparison behavior.
- `OverflowFlags` models no-signed-wrap and no-unsigned-wrap semantics as a bitmask enum.
- Arithmetic inference declarations cover add, sub, mul, division, ceil/floor div, remainder, min/max, bitwise ops, and shifts.
- `CmpPredicate` mirrors common comparison predicates for dialect-independent predicate evaluation.

## Control Flow
Callers pass operand `ConstantIntRanges` to operation-specific inference functions. `inferIndexOp` computes both native index-width and 32-bit-truncated results, compares them under the selected signed/unsigned mode, and unions results when precision differs. Extension and truncation helpers normalize ranges before arithmetic transfer functions are applied.

## Dependencies
The file includes `InferIntRangeInterface.h`, LLVM `ArrayRef`, bitmask enum support, and `optional`. It forward-declares `AffineExpr` and `ShapedDimOpInterface` to support shape and affine expression range inference.

## Integration Points
Dialect implementations of `InferIntRangeInterface` can call these helpers from their op-specific `inferResultRanges` code. Shape-related code can use `inferShapedDimOpInterface` and `inferAffineExpr` to bridge dimension or affine computations into integer range analysis.

## Risks
Index width handling is subtle: incorrect use of signed versus unsigned comparison mode can overstate precision or miss wraparound behavior. Overflow flags must match the exact source operation semantics. Truncation can produce non-uniform ranges, so callers should not assume every narrowed result remains a simple interval with the same meaning.

## Test/Build Signals
Unit and dialect tests should cover each arithmetic helper at range boundaries, signed and unsigned comparisons, 32-bit versus 64-bit index behavior, overflow flags, affine expressions, and dynamic shaped dimensions. Build signals include successful compilation of dialect range inference code that includes this utility header.
