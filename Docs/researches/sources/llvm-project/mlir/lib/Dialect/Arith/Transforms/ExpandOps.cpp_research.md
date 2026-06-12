# Research: sources/llvm-project/mlir/lib/Dialect/Arith/Transforms/ExpandOps.cpp

## Purpose
This file expands higher-level Arith operations into lower-level Arith and Vector operations that are easier to lower to LLVM or target-specific dialects. It covers integer division variants, min/max, special floating formats, scaling operations, and denormal flushing.

## Important APIs/data structures
The main pass is `ArithExpandOpsPass`. Reusable pattern population APIs include `populateCeilFloorDivExpandOpsPatterns`, `populateExpandBFloat16Patterns`, `populateExpandF4E2M1Patterns`, `populateExpandF8E8M0Patterns`, `populateExpandScalingExtTruncPatterns`, `populateExpandFlushDenormalsPatterns`, and `populateArithExpandOpsPatterns`.

## Control Flow
The pass builds a rewrite pattern set, marks Arith and Vector dialects legal, marks selected high-level ops illegal, conditionally adds format-specific expansion patterns based on pass options, and runs `applyPartialConversion`. Individual patterns replace ceil/floor division with div/compare/select sequences; integer min/max with compare/select; floating min/max with NaN-aware compare/select; bf16/f4/f8 conversions with bit manipulation; scaling ext/trunc with exponent extraction and multiply/divide; and `flush_denormals` with IEEE-like bit masking.

## Dependencies
Dependencies include Arith IR, Arith pass declarations, Vector IR, builtin type interfaces, type utilities, locations, and dialect conversion.

## Integration Points
This pass is commonly used before LLVM lowering or before dialects that do not support these high-level Arith ops. Pattern population functions let other passes reuse subsets.

## Risks
Some expansions depend on exact float encodings and are guarded by type checks or pass options. Non-default rounding modes are rejected for some truncation expansions. `flush_denormals` only handles IEEE-like float semantics.

## Test/build signals
Built in `MLIRArithTransforms`. Tests should check expanded IR for division semantics, NaN behavior, bf16/f4/f8 conversions, scaling operations, pass option gating, and dynamic legality of unsupported denormal cases.
