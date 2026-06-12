# Research: sources/llvm-project/mlir/lib/Transforms/Utils/DialectConversion.cpp

## Purpose

This file implements MLIR's generic dialect conversion framework. It applies conversion patterns against a `ConversionTarget`, rewrites operations, converts types and block signatures, handles source/target materializations, reconciles temporary `builtin.unrealized_conversion_cast` operations, and exposes entry points for partial, full, and analysis-only conversion.

## Important APIs/data structures

- `applyPartialConversion`, `applyFullConversion`, and `applyAnalysisConversion` are the public conversion entry points.
- `OperationConverter` coordinates traversal, per-operation legalization, final rewrite application, unrealized-cast reconciliation, and materialization legalization.
- `OperationLegalizer` checks target legality, tries folding, applies conversion patterns, recursively legalizes newly created or modified operations, and computes a cost model for legalization patterns.
- `ConversionPatternRewriter` is the public rewriter used by conversion patterns. It supports op replacement, multi-result replacement, block erasure, signature conversion, recursive legalization, remapped operand lookup, and in-place modification.
- `ConversionPatternRewriterImpl` stores conversion state: value mappings, pending rewrites, ignored/replaced ops, pattern-created/modified ops, unresolved materializations, region type converters, and listener/no-rollback bookkeeping.
- `IRRewrite` and subclasses model reversible mutations: block creation/erasure/move/inline/type conversion, operation creation/move/modification/replacement, value replacement, and unresolved materialization.
- `ConversionValueMapping` maps one value or value vector to another value vector and supports recursive-style lookup of replacement chains.
- `TypeConverter` implements type conversion callbacks, signature conversion, source/target materialization callbacks, type legality checks, and type-attribute conversion.
- `ConversionTarget` records legal/illegal/dynamic actions for operations, dialects, and unknown ops, including recursively legal operations.

## Control Flow

The main conversion path starts in `applyConversion`, which creates an `OperationConverter` inside an MLIR tracing action. `OperationConverter::applyConversion` walks the requested roots in preorder, skipping children of recursively legal operations, and calls `convert` for each operation.

`convert` delegates to `OperationLegalizer::legalize`. Legal operations succeed immediately, and recursively legal operations mark nested operations as ignored. Illegal or unknown operations may be folded before or after patterns depending on `DialectConversionFoldingMode`. Pattern legalization uses `PatternApplicator` callbacks: `canApplyPattern` prevents unsafe recursive pattern cycling, failure callbacks clean pattern state and roll back where possible, and success callbacks recursively legalize newly created and modified IR.

Rewriter state differs by configuration. With `allowPatternRollback`, mutations are represented as `IRRewrite` objects that can be rolled back if a pattern fails or committed after conversion succeeds. Without rollback, mutations are applied immediately through `notifyingRewriter`, and erased ops/blocks are tracked to avoid dangling internal state. On conversion success, `applyRewrites` commits delayed rewrites, then runs cleanup erasure with `SingleEraseRewriter`.

Type conversion flows through `ConversionPattern::matchAndRewrite`, which sets the active type converter, remaps operands via `remapValues`, and passes converted operand ranges to the pattern. Missing or mismatched converted values cause unresolved target materializations. Block and region signature conversion creates a new block, moves operations, replaces block uses, remaps/drops/replaces old block arguments, and erases the original block.

After all operations are legal, the converter reconciles framework-created `UnrealizedConversionCastOp`s. Cast chains that cancel out are replaced directly, dead casts are erased, pure type-conversion markers are dropped, and any remaining live materializations are either lowered through `TypeConverter` source/target materialization callbacks or reported as errors.

## Dependencies

The implementation depends on MLIR IR, builders, dominance, operation walking, function interfaces, pattern rewriting, `PatternApplicator`, `UnrealizedConversionCastOp`, and the public dialect conversion headers. It uses LLVM containers, debug logging, scoped printers, `ScopeExit`, tracing actions, and error reporting. Function signature conversion depends on `FunctionOpInterface`, and optional PDL integration is compiled under `MLIR_ENABLE_PDL_IN_PATTERNMATCH`.

## Integration Points

Conversion patterns integrate through `ConversionPattern`, `OpConversionPattern`, interface conversion patterns, and PDL rewrite functions. Dialects and passes define legality through `ConversionTarget`, type rewrites through `TypeConverter`, and materialization callbacks for live casts. `populateFunctionOpInterfaceTypeConversionPattern` and `populateAnyFunctionOpInterfaceTypeConversionPattern` provide reusable function-like signature conversion patterns.

The file also integrates with external listeners through `ConversionConfig::listener`, with debugging through `notifyCallback` and LLVM debug logs, and with analysis consumers through `legalizableOps` and `unlegalizedOps`. `ConversionPatternRewriter::legalize(Operation *)` and `legalize(Region *)` allow a conversion pattern to trigger recursive legalization on newly exposed IR.

## Risks

Rollback correctness is the dominant risk. Every mutation made through the conversion rewriter must either be represented by an `IRRewrite` or be applied immediately in no-rollback mode with all internal state updated. Listener support further complicates this because bulk block moves cannot produce precise delayed notifications, so the implementation switches to slower per-operation moves when a listener is attached.

Value mapping and materialization are also subtle. Replacements may be 1:N, values may be replaced by values of different types, and pure type-conversion casts must not be confused with user-requested replacements. Bad insertion points for materializations can violate dominance, so insertion points are computed from defining values and selected conservatively.

Type conversion can drop block arguments or operation results, requiring source materializations if old values still have users. If live unresolved materializations remain and no materialization callback can lower them, conversion fails with diagnostics. Analysis conversion clones a common isolated ancestor, so operation mapping back to original IR must stay correct.

## Test/build signals

Build signals include MLIR transform library targets and configurations with PDL pattern matching enabled or disabled. Runtime test signals should cover partial versus full conversion failure behavior, dynamic and recursively legal targets, rollback after failed patterns, no-rollback immediate mutation mode, folding before/after patterns, 1:N result replacement, block signature conversion, function-like type conversion, unresolved cast reconciliation, source/target materialization failure diagnostics, listener notification ordering, and analysis conversion mapping back to original operations. Debug builds add assertions for repeated value replacement, pending root updates, duplicate block conversion, invalid pattern success/failure behavior, and incorrect materialization result types.
