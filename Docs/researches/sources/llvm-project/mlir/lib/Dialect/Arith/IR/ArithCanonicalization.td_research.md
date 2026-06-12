# Research: sources/llvm-project/mlir/lib/Dialect/Arith/IR/ArithCanonicalization.td

## Purpose

This TableGen file defines declarative canonicalization patterns for Arith dialect operations. It is compiled into `ArithCanonicalization.inc` and included by `ArithOps.cpp`, where operation `getCanonicalizationPatterns` hooks register selected generated patterns. The patterns simplify arithmetic expression trees, remove redundant casts, fold constants through nested operations, and rewrite select/compare idioms.

## Important APIs/data structures

The file includes `PatternBase.td` and `ArithOps.td`. It defines reusable `NativeCodeCall` helpers such as `GetZeroAttr`, `AddIntAttrs`, `SubIntAttrs`, `MulIntAttrs`, `AndIntAttrs`, `OrIntAttrs`, `XorIntAttrs`, `MergeOverflow`, and `InvertPredicate`. It defines constraints including `TypesMatch`, `IntAttrTypeMatchesResult`, `IsEqualityCmpIPredicate`, `IsScalarOrSplatNegativeOne`, `IsScalarOrSplatOne`, `ValueWiderThan`, `TruncationMatchesShiftAmount`, and `IsNegZeroFloat`.

The generated pattern classes are named and referenced from C++, for example `AddIAddConstant`, `AddISubConstantRHS`, `MulIMulIConstant`, `AddUIExtendedToAddI`, `SubUIExtendedToSubI`, `MulSIExtendedRHSOne`, `XOrINotCmpI`, `CmpIExtSI`, `SelectNotCond`, `IndexCastOfExtSI`, `BitcastOfBitcast`, `ExtSIOfExtUI`, `AndOfExtUI`, `OrOfExtSI`, `TruncIExtSIToExtSI`, `TruncIShrSIToTrunciShrUI`, `TruncFSIToFPToSIToFP`, `SubFOfNegZero`, `MulFOfNegF`, and `DivFOfNegF`.

## Control Flow

The file is declarative: TableGen reads the pattern definitions and emits C++ rewrite pattern classes. `ArithOps.cpp` includes the generated header in an anonymous namespace, then individual operation hooks add the relevant pattern classes to `RewritePatternSet`.

The integer patterns canonicalize nested add/sub/mul/xor/and/or constants, propagate or conservatively merge overflow flags, simplify extended arithmetic operations whose secondary result is unused, and push bitwise operations below compatible integer extensions. Comparison patterns drop redundant equality comparisons through matching extensions. Select patterns simplify inverted or redundant nested selects and turn `select(pred, false, true)` into logical not. Cast patterns remove redundant index casts, bitcasts, extension chains, and truncation of extension bits. Floating-point patterns are more cautious and often require the default rounding mode before replacing `subf(-0, x)`, `mulf(negf x, negf y)`, `divf(negf x, negf y)`, or truncation after integer-to-float conversion.

## Dependencies

The generated code depends on helper functions implemented in `ArithOps.cpp`, especially integer-attribute arithmetic, overflow flag merging, predicate inversion, scalar/element bit-width queries, and integer/splat constant extraction. It also depends on Arith op definitions and attribute enum names from `ArithOps.td`.

## Integration Points

This file integrates with the Arith dialect CMake rule that sets `LLVM_TARGET_DEFINITIONS` and runs `mlir_tablegen(... -gen-rewriters)`. The generated patterns are registered by per-op C++ hooks, so adding a pattern here is not enough unless that generated class is added to the corresponding `getCanonicalizationPatterns` method. The patterns also encode assumptions shared with fold hooks in `ArithOps.cpp`; for example, commutative operations are expected to canonicalize constants to the right-hand side.

## Risks

The highest risks are semantic preservation around overflow flags, rounding modes, sign/zero extension attributes, and floating-point signed zero/NaN behavior. Several patterns intentionally leave TODOs for overflow flag preservation. Native code calls must keep matching C++ helper signatures and names. Constraints based on scalar or splat constants may reject non-splat shaped constants, so broadening them requires matching fold support. Because patterns are generated, errors can surface as build failures in generated C++ or as subtle canonicalizer miscompiles.

## Test/build signals

Build signals include successful generation of `ArithCanonicalization.inc` and compilation of `ArithOps.cpp`. Test signals should include canonicalizer tests for each named pattern family: nested integer constants, overflow-flag merging, unused extended-op result replacement, extension/bitwise movement, compare-through-extension, select simplification, index/bitcast removal, truncation after extension/shift, and floating-point rewrites under default and non-default rounding modes.
