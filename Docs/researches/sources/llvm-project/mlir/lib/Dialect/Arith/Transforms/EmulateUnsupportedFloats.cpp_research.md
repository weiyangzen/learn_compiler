# Research: sources/llvm-project/mlir/lib/Dialect/Arith/Transforms/EmulateUnsupportedFloats.cpp

## Purpose
This file implements a pass that promotes operations using unsupported floating-point types to a supported target float type. It inserts extension materializations on operands, clones operations at the promoted type, and truncates results back.

## Important APIs/data structures
`EmulateUnsupportedFloatsPass` is generated from Arith pass TableGen. `EmulateFloatPattern` is a `ConversionPattern` that rewrites any illegal non-region operation. Public helpers are `populateEmulateUnsupportedFloatsConversions`, `populateEmulateUnsupportedFloatsPatterns`, and `populateEmulateUnsupportedFloatsLegality`.

## Control Flow
The pass parses target and source float type strings with `arith::parseFloatType`, rejects invalid strings and target/source overlap, builds a `TypeConverter`, populates patterns and legality, then runs `applyPartialConversion`. The converter maps source scalar and shaped element types to the target type and uses `arith.extf` as target materialization. The generic pattern clones an illegal op with converted operands/result types and inserts `arith.truncf` for results whose original type differs.

## Dependencies
Dependencies include Arith IR/utils, Vector IR, dialect conversion, location and pattern APIs, and LLVM helper utilities.

## Integration Points
The legality function marks Arith ops and arithmetic-performing Vector ops dynamically legal. It leaves most unknown ops legal and explicitly legalizes bitcast, extf, truncf, constants, select, and vector broadcast.

## Risks
Region-bearing operations are not rewritten. The rewrite is intentionally generic, so op semantics must remain valid after type promotion. Empty source-type lists only warn and produce a no-op pass.

## Test/build signals
Built in `MLIRArithTransforms`. Tests should cover scalar/vector promotion, truncation of results, invalid type-string diagnostics, no-op warnings, and non-rewrite of operations with regions.
