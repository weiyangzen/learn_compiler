# Research: sources/llvm-project/mlir/lib/Dialect/Utils/StaticValueUtils.cpp

## Purpose
Implements utilities for working with mixed static/dynamic values represented as `OpFoldResult`, especially integer constants, index lists, shape components, and loop trip counts.

## Important APIs/data structures
Important APIs include zero/one predicates, `getOffsetsSizesAndStrides`, `dispatchIndexOpFoldResult(s)`, `getAsOpFoldResult`, `getAsIndexOpFoldResult`, `getConstantAPIntValue`, `getConstantIntValue(s)`, equality checks for constants or SSA values, `getMixedValues`, `decomposeMixedValues`, `getValuesSortedByKey`, `constantTripCount`, validity checks for sizes/offsets/strides, and dynamic index list folding helpers.

## Control Flow
The helpers dispatch between `Attribute` and `Value` arms of `OpFoldResult`. Constant extraction uses pattern matching for SSA constants and direct integer attributes. Mixed value construction replaces dynamic sentinels with SSA values and static entries with integer attributes. `constantTripCount` validates bitwidth/type consistency, handles zero or negative/infinite step cases, computes `ub - lb` from constants or a callback, and returns ceil-divided iteration count when possible. Folding helpers replace dynamic SSA constants with attributes when nonnegative or nonzero constraints allow it.

## Dependencies
Depends on MLIR attributes, matchers, LLVM `APInt`/`APSInt`, STL extras, debug logging, and math helpers.

## Integration Points
Used across dialects for slice offsets/sizes/strides, static shape extraction, canonicalization, loop reasoning, and assembly of mixed static/dynamic operand segments.

## Risks
Some behavior intentionally ignores integer bitwidth differences for index-like comparisons. `constantTripCount` is conservative for index overflow and mismatched bound types. Invalid `OpFoldResult` types can trigger casts/assertions.

## Test/build signals
Tests should cover attribute and SSA constant extraction, mixed value round trips, equality by constant value versus SSA identity, sorting by attribute keys, trip count signed/unsigned corner cases, and folding constraints for offsets/sizes/strides.
