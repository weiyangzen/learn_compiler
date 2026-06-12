# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IR/TransformOps.td

## Purpose
Defines the core Transform dialect operations in TableGen. The file models transform control flow, pattern application, payload navigation, matching, symbol calls, debugging, and result forwarding.

## Important APIs/data structures
Key ops include `transform.sequence`, `transform.alternatives`, `transform.foreach`, `transform.foreach_match`, `transform.named_sequence`, `transform.include`, `transform.yield`, `transform.apply_patterns`, `transform.apply_conversion_patterns`, `transform.apply_registered_pass`, navigation ops such as `get_parent_op`, `get_result`, `get_operand`, and match ops such as `match.operation_name` and `match.param.cmpi`. The ops rely heavily on `TransformOpInterface`, `MemoryEffectsOpInterface`, `RegionBranchOpInterface`, `MatchOpInterface`, `PossibleTopLevelTransformOpTrait`, `TransformEachOpTrait`, and type constraints for transform handles, value handles, and params.

## Control flow
`sequence` executes nested transforms in order with configurable silenceable-failure propagation. `alternatives` tries regions until one succeeds and rolls back failed alternatives by cloning the payload scope. `foreach` zips mapped payload associations and executes its body per element. `foreach_match` walks payload IR, tries matcher/action symbol pairs, and accumulates action results. `include` dispatches a callable named sequence, and `yield` returns transform values from regions.

## Dependencies
The file includes MLIR call, cast, control-flow, infer-type, side-effect, function, asm, region-kind, and symbol interfaces, plus Transform dialect attrs, dialect definition, match interfaces, and transform interfaces.

## Integration points
Generated op declarations/definitions are consumed by Transform dialect C++ implementation and documentation targets. Pattern descriptor ops integrate with greedy rewrite and dialect conversion. Symbol-using ops integrate with `transform.named_sequence` and symbol tables.

## Risks
Handle consumption and repeated payload associations can cause invalidation bugs if memory effects are wrong. Region control-flow signatures must stay synchronized with yielded/result types. `alternatives` rollback depends on scoped isolated payload roots. Pass and conversion wrappers can mutate payload IR broadly.

## Test/build signals
Build health depends on TableGen generation for op decls/defs and verifier hooks declared here. Lit tests should cover parsing/printing, verifier failures, side-effect behavior, interpreter execution, handle invalidation, and pattern/conversion failure modes.
