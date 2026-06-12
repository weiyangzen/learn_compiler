# Research: sources/llvm-project/mlir/lib/Dialect/Math/Transforms/ExtendToSupportedTypes.cpp

## Purpose
This file implements a Math dialect legalization pass that rewrites operations on unsupported floating-point types by extending operands/results to a supported target type and truncating results back to original types.

## Important APIs/data structures
`populateExtendToSupportedTypesTypeConverter` configures type conversions for scalar and shaped float types. `populateExtendToSupportedTypesConversionTarget` marks Math ops dynamically legal through the converter and keeps `math.fma`, `arith.extf`, and `arith.truncf` legal. `ExtendToSupportedTypesRewritePattern` converts arbitrary illegal ops. `ExtendToSupportedTypesPass` parses pass options and applies partial conversion.

## Control Flow
The pass parses the target float type string and extra supported source type strings. It treats f64 and f32 as supported by default, builds a `TypeConverter`, constructs a dynamic conversion target, registers the generic conversion pattern, and runs `applyPartialConversion`. The rewrite clones an op with converted operand/result types via `convertOpResultTypes`, inserts `arith.truncf` for results whose legalized type differs from the original, and replaces the old op.

## Dependencies
The file depends on Arith IR and utilities, Math IR, Math transform pass declarations, diagnostics, pattern matching, type utilities, dialect conversion infrastructure, and LLVM `SetVector`.

## Integration Points
This pass integrates with Math lowering pipelines for targets that only support specific floating-point widths. It is reusable through the public populate functions for clients that build custom conversion pipelines.

## Risks
The generic pattern matches any operation, so legality is controlled primarily by the conversion target and type converter. Incorrect supported-type options can either reject valid IR or leave unsupported operations unchanged. The target materialization always uses `arith.extf` with `contract` fast-math, and result repair uses `arith.truncf`, so semantic expectations around precision and fast-math must be clear.

## Test/build signals
Tests should cover invalid type option diagnostics, default f32/f64 support, extra supported types, scalar/vector/tensor conversions, insertion of ext/trunc materializations, legal `math.fma`, and partial conversion failures. Build success depends on generated pass declarations and DialectConversion support.
