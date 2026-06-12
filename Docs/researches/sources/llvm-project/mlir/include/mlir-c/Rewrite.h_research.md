# Research: sources/llvm-project/mlir/include/mlir-c/Rewrite.h

## Purpose
This header exposes C APIs for MLIR rewrite infrastructure: rewriter insertion and mutation, greedy pattern application, dialect conversion, type conversion, rewrite/conversion pattern callbacks, pattern sets, and optional PDL integration.

## Important APIs/Data Structures
- Opaque handles include `MlirRewriterBase`, `MlirPatternRewriter`, `MlirConversionPatternRewriter`, `MlirRewritePatternSet`, `MlirFrozenRewritePatternSet`, `MlirConversionTarget`, `MlirTypeConverter`, and conversion/greedy config handles.
- Enums configure greedy rewrite strictness, region simplification, and dialect-conversion folding mode.
- Callback structs model `RewritePattern::matchAndRewrite` and `ConversionPattern::matchAndRewrite`.
- Optional PDL APIs expose pattern modules, PDL values, result lists, and native rewrite/constraint callbacks.

## Control Flow
Clients create pattern sets and patterns, freeze sets, configure greedy or conversion drivers, apply rewrites or conversions to operations/modules, and destroy owned configs/sets. Rewriter APIs manage insertion points, cloning, region/block movement, replacement, erasure, and in-place modification notifications.

## Dependencies
It depends on `mlir-c/IR.h`, `mlir-c/Support.h`, and `mlir/Config/mlir-config.h`. Optional PDL declarations depend on `MLIR_ENABLE_PDL_IN_PATTERNMATCH`.

## Integration Points
The header connects C clients to canonicalization-style rewrites, transform dialect pattern descriptors, dialect conversion, external pattern implementations, and PDL-native hooks.

## Risks
Ownership transfer is central: patterns transfer to sets, sets transfer to frozen sets, and inserted operations/blocks move into IR. In-place modification must be finalized or canceled. Conversion legality and type materialization must be configured consistently.

## Test/Build Signals
Tests should cover insertion point behavior, operation replacement/erasure, greedy driver configuration getters/setters, rewrite and conversion callbacks, conversion target legality, type conversion, and PDL callback registration when enabled.
