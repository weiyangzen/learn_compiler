# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDLInterp/IR/PDLInterpOps.td

## Purpose
Defines the lower-level interpreter dialect used to execute PDL pattern matching and rewriting.

## Important APIs/Data Structures
`PDLInterp_Dialect` names `pdl_interp`, depends on PDL, and defines matcher/rewriter module naming helpers. Operation families include predicate terminators (`apply_constraint`, `are_equal`, `check_*`, `is_not_null`), switch terminators (`switch_*`), control ops (`branch`, `foreach`, `continue`, `finalize`, `record_match`), creation ops (`create_attribute`, `create_operation`, `create_type`, `create_types`, `create_range`), navigation ops (`get_attribute`, `get_operand(s)`, `get_result(s)`, `get_users`, `get_defining_op`, `get_value_type`), and rewrite ops (`apply_rewrite`, `erase`, `replace`).

## Control Flow
Interpreter matching is explicit CFG. Predicate ops branch to true/false successors. Switch ops dispatch to case/default successors. `foreach` iterates over PDL ranges and continues via `pdl_interp.continue`. `record_match` records successful matches and branches to the next matcher block; rewrite functions finalize with `pdl_interp.finalize`.

## Dependencies
Includes PDL types, function interfaces, symbol interfaces, and side-effect interfaces.

## Integration Points
Generated from PDL patterns and consumed by interpreter/bytecode execution. The dialect bridges high-level PDL to efficient matching primitives and external rewrite invocation.

## Risks
Successor ordering and case arrays must stay aligned. Nullability semantics are subtle for extraction/navigation operations. `create_operation` inferred result handling and `record_match` metadata must remain consistent with PDL lowering and interpreter runtime expectations.

## Test/Build Signals
Signals include TableGen generation, parser/printer tests, verifier tests for successor/case counts and range types, and integration tests lowering PDL patterns to `pdl_interp` and executing matches/rewrites.
