# Research: sources/llvm-project/mlir/include/mlir/Transforms/DialectConversion.h

## Purpose

`DialectConversion.h` declares MLIR's generic dialect conversion framework for legalizing operations and types through rewrite patterns, type converters, conversion targets, and conversion drivers.

## Important APIs and Data Structures

- `TypeConverter` registers type conversions, source/target materializations, type-attribute conversions, and block signature conversions.
- `TypeConverter::SignatureConversion` maps original inputs to new types or replacement values.
- `ConversionPattern`, `OpConversionPattern`, `OpInterfaceConversionPattern`, and `OpTraitConversionPattern` adapt rewrite patterns to converted operands, including 1:N conversions.
- `ConversionPatternRewriter` adds conversion-specific replacement, remapping, block/region signature conversion, rollback-aware behavior, and operation replacement APIs.
- `ConversionTarget` records legal, illegal, dynamic, recursive, dialect-level, and unknown-operation legality.
- `PDLConversionConfig` and `registerConversionPDLFunctions` connect PDL pattern matching when enabled.
- `ConversionConfig` controls diagnostics, unlegalized/legalizable sets, listeners, materialization mode, rollback, folding mode, and debug materialization tags.
- Entry points include `applyPartialConversion`, `applyFullConversion`, `applyAnalysisConversion`, and `reconcileUnrealizedCasts`.

## Control Flow

Clients define a conversion target, populate conversion patterns, optionally configure a type converter and conversion config, and call a conversion entry point. The driver walks nested operations, checks legality, applies patterns with converted operands, rewrites block signatures, inserts materializations or unrealized casts for type mismatches, rolls back failed patterns when enabled, and reconciles casts at the end.

## Dependencies

The header depends on MLIR config, frozen rewrite pattern sets, rewrite infrastructure, operation/type/value concepts, PDL pattern support when enabled, LLVM deterministic maps/string maps, and type traits.

## Integration Points

Dialect lowerings and legalization passes use this framework extensively. It interacts with pattern rewriters, type conversion, function signature conversion utilities, listeners, PDL patterns, unrealized conversion casts, and pass pipelines.

## Risks

Pattern API restrictions differ from normal greedy rewrites. Rollback mode delays some replacements and can expose original uses during matching. Disabling rollback is faster but can leave mixed IR after failure. Missing materializations can leave unresolved casts or fail conversion. Dynamic legality callbacks must be deterministic and complete.

## Test and Build Signals

Signals include dialect conversion tests for full/partial/analysis modes, 1:N type conversion, signature conversion, rollback behavior, materialization insertion, unrealized cast reconciliation, dynamic legality, recursive legality, listener notifications, and verifier-clean lowered IR.
