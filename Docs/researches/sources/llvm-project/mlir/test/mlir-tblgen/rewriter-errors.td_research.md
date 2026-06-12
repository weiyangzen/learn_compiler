# Research: sources/llvm-project/mlir/test/mlir-tblgen/rewriter-errors.td

## Purpose
This file verifies expected error diagnostics for invalid Declarative Rewrite Rule patterns. Each run defines one `ERROR*` macro and expects `mlir-tblgen -gen-rewriters` to reject the pattern.

## Important APIs/Data Structures
It defines dialect `A_Dialect`, ops `OpA`, `OpB`, `OpC`, and `OpD`, plus conditional `Pat` records. The invalid constructs include malformed `NativeCodeCall` matchers, binding symbols to native matcher calls, nested DAG matching inside native calls, invalid nested return type DAGs, explicit root return types, malformed type constraints, and non-variadic inputs for variadic operands.

## Control Flow
Each run line executes `not mlir-tblgen` with one `-DERRORn` macro. The preprocessor enables exactly one bad pattern, and FileCheck validates the diagnostic location and message for that case. This isolates errors so one failure mode does not mask another.

## Dependencies
The file includes `mlir/IR/OpBase.td` and `mlir/IR/PatternBase.td`. It depends on DRR validation for native code calls, return type builders, type constraints, and variadic operand handling.

## Integration Points
This test protects developer diagnostics for invalid rewrite patterns. It integrates with the pattern generator front-end rather than runtime pattern application.

## Risks
The checks are diagnostic-text-sensitive. Some invalid constructs reflect current limitations rather than inherent impossibility, so future DRR feature work may legitimately change expected errors.

## Test/Build Signals
There are eight `not mlir-tblgen -gen-rewriters` run lines, each with an `ERRORn` check prefix. Passing means every invalid pattern is rejected with the expected diagnostic.
