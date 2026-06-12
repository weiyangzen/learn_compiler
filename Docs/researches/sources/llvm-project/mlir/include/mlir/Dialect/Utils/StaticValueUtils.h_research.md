# Research: sources/llvm-project/mlir/include/mlir/Dialect/Utils/StaticValueUtils.h

## Purpose
`StaticValueUtils.h` declares common helpers for mixed static/dynamic integer values in MLIR. It standardizes conversions between `Value`, `Attribute`, and `OpFoldResult`, especially for offsets, sizes, strides, dimensions, loop bounds, and shape-like operands.

## Important APIs/Data Structures
Zero/one predicates include `isZeroInteger`, `isZeroFloat`, `isZeroIntegerOrFloat`, and `isOneInteger`. `Range` groups an offset, size, and stride as `OpFoldResult`s, and `getOffsetsSizesAndStrides` splits arrays of ranges into separate vectors.

Conversion helpers include `dispatchIndexOpFoldResult`, `dispatchIndexOpFoldResults`, `getSimplifiedOfrAndStaticSizePair`, `extractFromIntegerArrayAttr`, `getAsOpFoldResult`, `getAsIndexOpFoldResult`, `getConstantAPIntValue`, `getConstantIntValue`, and `getConstantIntValues`. Equality and validation helpers include `isConstantIntValue`, `areAllConstantIntValue`, `areConstantIntValues`, `isEqualConstantIntOrValue`, `isEqualConstantIntOrValueArray`, `hasValidSizesOffsets`, and `hasValidStrides`.

Mixed-value APIs include `getMixedValues` and `decomposeMixedValues`. Folding helpers include `foldDynamicIndexList`, `foldDynamicOffsetSizeList`, and `foldDynamicStrideList`. `constantTripCount` computes static loop trip counts when possible. `SaturatedInteger` models dynamic values as saturated symbolic integers for shape arithmetic.

## Control Flow
The utilities generally inspect an `OpFoldResult`: integer attributes are kept static, constant-producing SSA values may be converted to attributes, and unresolved SSA values are retained as dynamic entries. Validation helpers re-check folded offsets/sizes/strides to avoid creating invalid canonical forms. `constantTripCount` handles constant or callback-computed bound differences and returns no value when the trip count cannot be proven.

## Dependencies
The file depends on MLIR builders, builtin attributes, op definitions, LLVM small-vector utilities, and core shaped-type conventions such as `ShapedType::kDynamic`. It interoperates with arith constants through declarations and comments but keeps value-materialization helpers outside this header.

## Integration Points
Shape-carrying dialects use these utilities for builders, parsers, canonicalizers, and verifiers that accept mixed static/dynamic operands. It is directly included by reshape utilities and is useful for tensor slicing, memref/view operations, vector transfer shapes, and loop trip-count reasoning.

## Risks
The utilities intentionally ignore some integer bitwidth/type differences for index-like comparisons; this is useful but can hide mismatches if used outside shape/index contexts. Folding must preserve validity: invalid negative sizes or zero strides are intentionally not folded by the safer offset/stride helpers. `SaturatedInteger` treats dynamic values symbolically, so callers must not interpret a saturated result as a concrete value.

## Test/Build Signals
Coverage is indirect through canonicalization and verification tests for operations with mixed static and dynamic operands. Build signals come from downstream users expecting these declarations to match implementations. Regressions often show up as changed printed operands/attributes, invalid folded slices, or altered loop trip-count simplifications.
