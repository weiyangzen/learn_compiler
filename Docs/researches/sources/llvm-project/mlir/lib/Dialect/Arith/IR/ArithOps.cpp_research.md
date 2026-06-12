# Research: sources/llvm-project/mlir/lib/Dialect/Arith/IR/ArithOps.cpp

## Purpose

This file implements Arith dialect operation behavior: folding, verification, parsing/printing, canonicalization registration, comparison predicate helpers, cast compatibility checks, extended arithmetic result folding, speculation checks for division/remainder, and public helpers for reduction identities and reduction operation construction. It includes generated op and enum method definitions at the end and is the main hand-written semantic implementation for `mlir/Dialect/Arith/IR/Arith.h`.

## Important APIs/data structures

Public helpers include `arith::invertPredicate`, `arith::getZeroConstant`, integer and floating `applyCmpPredicate` overloads, `arith::getIdentityValueAttr`, `arith::getNeutralElement`, `arith::getIdentityValue`, and `arith::getReductionOp`. Most operation-specific APIs are methods on generated op classes, especially `fold`, `verify`, `areCastCompatible`, `getCanonicalizationPatterns`, `getAsmResultNames`, `parse`, `print`, and `getSpeculatability`.

Important local helpers include integer attribute arithmetic functions used by generated canonicalization patterns, `mergeOverflowFlags`, `convertArithRoundingModeToLLVMIR`, `getI1SameShape`, `getBoolAttribute`, `foldDivMul`, division speculatability helpers, cast type classifiers, `convertFloatValue`, `CmpFIntToFPConst`, and `SelectToExtUI`.

The file uses MLIR attributes and types (`IntegerAttr`, `FloatAttr`, `DenseElementsAttr`, `ShapedType`, `VectorType`, `TensorType`, `MemRefType`, `IndexType`), LLVM numerics (`APInt`, `APSInt`, `APFloat`, rounding modes), and UB poison matchers.

## Control Flow

The first section defines pattern helpers and includes generated canonicalization classes from `ArithCanonicalization.inc`. Constant ops then define result naming, verification, classof helpers, builders for integer/float/index constants, and folding to the stored attribute.

Integer arithmetic fold hooks apply simple identities first, then constant-fold through APInt helpers while avoiding undefined behavior. Add/sub/mul fold zero/one and inverse patterns. Extended add/sub/mul operations fold zero/one operands and constant low/high or carry/borrow results. Division, ceil/floor division, and remainder folds reject division by zero and signed overflow cases instead of creating invalid constants, and speculatability checks require divisor ranges that exclude UB values.

Bitwise operations fold zero/all-ones and complementary xor idioms, and register generated canonicalizations for nested constants and extension movement. Floating operations fold identities and constants with the operation's rounding mode where relevant; several canonicalizations are guarded by default rounding-mode checks to avoid changing semantics. Min/max variants account for NaN or infinity behavior according to the operation.

Cast verification is organized around reusable type predicates and width checks. Integer/floating extension and truncation folds collapse chains and constant-convert only when safe. Float conversion helpers reject non-representable or precision-losing conversions. Integer-to-float and float-to-integer folds use APFloat conversion APIs. Index casts sign- or zero-extend/truncate constants and remove lossless round trips. Bitcast folds dense elements, poison, and scalar int/float bit reinterpretation.

Comparison folding handles equal operands, i1 comparisons against zero/one, constant-side normalization, APInt/APFloat constant comparison, and a C++ rewrite that turns comparisons of integer-to-float values against safe constants into integer comparisons. Select folding handles identical arms, constant conditions, poison arms, boolean select idioms, equality-select simplifications, dense element selection, custom parse/print, and shaped condition verification. Shift ops fold zero shifts and bounded constant shifts. The final reduction helpers map Arith binary ops to `AtomicRMWKind` identities and builders.

## Dependencies

The file depends on Arith IR declarations, common folders, UB matchers, builders, builtin attribute interfaces, matchers, op implementation, pattern rewrite support, type utilities, logical results, LLVM APInt/APFloat/APSInt, floating-point mode support, and generated Arith op/enum includes. It also depends on pattern classes generated from `ArithCanonicalization.td`.

## Integration Points

This is the main integration point between generated Arith op declarations and MLIR's folding/canonicalization infrastructure. CMake compiles it into `MLIRArithDialect`, and TableGen-generated pattern classes are registered here. The public reduction helpers are used by reductions and atomic-like lowering code outside this file. Speculatability hooks integrate with transformations that move or duplicate operations only when UB cannot be introduced. Cast compatibility hooks integrate with cast interfaces and generic cast canonicalization.

## Risks

The main risks are semantic edge cases. Integer division and remainder must never fold through division by zero or signed overflow. Shift folding must reject shift amounts greater than or equal to bit width. Floating folds must preserve rounding mode, signed zero, infinity, and NaN behavior. Cast folding must not introduce precision loss unless the operation semantics allow it. Shaped types require static shape for dense boolean attrs; dynamic shaped tensors may block zero-folding. Some TableGen patterns have TODOs for overflow flags, so consumers should not assume all flags are perfectly preserved after canonicalization.

## Test/build signals

Build signals include compiling `ArithOps.cpp` with generated `ArithCanonicalization.inc`, `ArithOps.cpp.inc`, and enum includes. Test signals should include parser/printer tests for `arith.select`, verifier tests for constants and cast widths, folding tests for every integer/floating op family, UB-sensitive division/remainder/shift negative tests, canonicalizer tests for generated pattern classes, speculatability tests using divisor range information, and reduction identity tests for integer and floating `AtomicRMWKind` mappings.
