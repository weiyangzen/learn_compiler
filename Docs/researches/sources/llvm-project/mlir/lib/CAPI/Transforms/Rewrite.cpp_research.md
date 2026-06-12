# Research: sources/llvm-project/mlir/lib/CAPI/Transforms/Rewrite.cpp

## Purpose
This file implements the C API for MLIR rewrite and dialect-conversion infrastructure. It exposes rewriter insertion/mutation operations, `IRRewriter`, rewrite pattern sets, frozen pattern sets, greedy rewrite configuration and drivers, conversion configuration and targets, type converters, external rewrite/conversion patterns, and optional PDL pattern module callbacks.

## Important APIs/data structures
Key C handles include `MlirRewriterBase`, `MlirPatternRewriter`, `MlirConversionPatternRewriter`, `MlirRewritePatternSet`, `MlirFrozenRewritePatternSet`, `MlirGreedyRewriteDriverConfig`, `MlirConversionConfig`, `MlirConversionTarget`, `MlirTypeConverter`, `MlirConversionPattern`, `MlirRewritePattern`, and optional PDL handles. C++ backing types include `RewriterBase`, `IRRewriter`, `PatternRewriter`, `ConversionPatternRewriter`, `RewritePatternSet`, `FrozenRewritePatternSet`, `GreedyRewriteConfig`, `ConversionConfig`, `ConversionTarget`, `TypeConverter`, `ConversionPattern`, and `RewritePattern`.

## Control Flow
Rewriter APIs unwrap the rewriter and directly manipulate insertion points, blocks, regions, operations, and value uses. Pattern-set APIs allocate sets, transfer ownership of patterns into sets, and freeze mutable sets into `FrozenRewritePatternSet`. Greedy configuration APIs map C enums to C++ enum values and set/get rewrite limits and simplification options. Driver functions apply greedy rewrites, walk-and-apply patterns, or run partial/full dialect conversion. Type converter APIs install C callbacks that may decline conversion, convert to null, or return a wrapped type. External pattern classes store C callback bundles, call construct/destruct hooks, and delegate `matchAndRewrite` to C callbacks. Optional PDL APIs convert PDL values/results and register rewrite/constraint callbacks when PDL pattern matching is enabled.

## Dependencies
The file includes public C rewrite/support/transform headers, C API IR/rewrite/support/wrap helpers, MLIR attributes, generated PDL pattern-match support, pattern match headers, frozen rewrite pattern sets, dialect conversion, greedy pattern rewrite driver, and walk pattern rewrite driver.

## Integration Points
These APIs let C embedders and language bindings participate in MLIR canonicalization and conversion pipelines. They operate on operations, blocks, regions, values, and types from `IR.cpp`, use pass infrastructure through transform pipelines, and can be linked via `MLIRCAPITransforms`.

## Risks
Ownership transfer is subtle: freezing moves out of a pattern set, adding a pattern transfers ownership into the set, and PDL module conversion can take module ownership. Rewriter calls require valid insertion points and IR mutation legality. External callbacks must not keep transient operand/vector pointers beyond the callback. Some enum conversion functions rely on exhaustive switch handling. `mlirConversionConfigGetFoldingMode` lacks an explicit unreachable/default after the switch, so future enum expansion could expose undefined behavior.

## Test/build signals
Build coverage is through `MLIRCAPITransforms`. Tests should create rewriters, mutate IR, add external rewrite and conversion patterns, run greedy rewrites with configuration options, apply full and partial conversions with legal/illegal targets, exercise type converter callbacks, and cover PDL callbacks when `MLIR_ENABLE_PDL_IN_PATTERNMATCH` is enabled.
