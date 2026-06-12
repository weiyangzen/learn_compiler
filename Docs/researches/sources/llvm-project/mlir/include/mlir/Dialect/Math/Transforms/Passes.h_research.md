# Research: sources/llvm-project/mlir/include/mlir/Dialect/Math/Transforms/Passes.h

## Purpose
This header declares Math transform pass entry points, registration hooks, and pattern population utilities.

## Important APIs/data structures
Generated pass declarations and registration are included via `Passes.h.inc`. Manual APIs include `populateExpansionPatterns`, `populateMathAlgebraicSimplificationPatterns`, `MathPolynomialApproximationOptions`, polynomial approximation population functions, F32 expansion and polynomial approximation predicates, `populateUpliftToFMAPatterns`, and extend-to-supported-types conversion helpers.

## Control flow
Pass clients include this header to register or create generated passes. Pattern clients create a `RewritePatternSet`, then call population functions to add expansion, simplification, approximation, FMA uplift, or type-extension conversion patterns. Predicate-based APIs allow selective rewriting by operation mnemonic.

## Dependencies
The header depends on MLIR pattern matching, pass infrastructure, conversion target, rewrite pattern set, type converter, LLVM `function_ref`, and `SetVector`. Generated pass declarations come from `Passes.td`.

## Integration points
It integrates Math ops with lowering pipelines: expanding complex math ops, approximating functions, legalizing unsupported low-precision math types, and recognizing multiply-add sequences as `math.fma`.

## Risks
The legacy polynomial approximation overload also performs F32 expansion, unlike the predicate-based approximation overload. Pipeline authors must choose APIs carefully to avoid unexpected type conversions or approximations. Predicate callbacks should be stable against operation mnemonic changes.

## Test/build signals
Tests should cover generated pass registration, selective `ops=` expansion, approximation pattern selection, F32 extension/truncation around unsupported types, and FMA uplift respecting fast-math requirements.
