# Research: sources/llvm-project/mlir/lib/Analysis/DataFlow/IntegerRangeAnalysis.cpp

## Purpose
Implements sparse integer range analysis used by transformations that reason about signedness, branch feasibility, and integer bounds.

## Important APIs/data structures
`staticallyNonNegative` queries `IntegerValueRangeLattice` states. `IntegerValueRangeLattice::join` adds a widening budget. `IntegerRangeAnalysis` consumes `InferIntRangeInterface`, `LoopLikeOpInterface`, and `ConstantIntRanges`.

## Control Flow
Operation visits delegate to `InferIntRangeInterface` when available and join inferred result ranges. Non-interface operations are set to entry states. Non-control-flow region arguments can be inferred from an operation's range interface. Loop induction variables infer signed min/max from lower/upper bounds and step, adjust exclusive positive upper bounds by subtracting one, handle negative steps by swapping bounds, and join only meaningful ranges. Widening forces a value to max range after 128 merge-site changes.

## Dependencies
Depends on sparse analysis, dataflow framework, MLIR IR/type utilities, control-flow and integer-range inference interfaces, loop-like interface, debug string helpers, LLVM APInt utilities, and optional values.

## Integration Points
Dialects implement `InferIntRangeInterface` for operation-specific range transfer. Loop-like operations provide bounds for induction variable precision. Other analyses query `staticallyNonNegative` through a `DataFlowSolver`.

## Risks
The widening budget trades precision for termination, especially in loops. Unknown bounds produce signed min/max extremes. Positive-step fallback for undiscoverable steps may be conservative but imprecise. Range inference only applies to values represented by integer range lattices.

## Test/build signals
Tests should cover interface inference, loop static/dynamic bounds, negative steps, empty/invalid inferred ranges, widening on ratcheting loops, and `staticallyNonNegative` success/failure paths.
