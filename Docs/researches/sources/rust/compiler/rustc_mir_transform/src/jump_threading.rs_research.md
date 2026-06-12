# Research: sources/rust/compiler/rustc_mir_transform/src/jump_threading.rs

## Purpose
`jump_threading.rs` implements the `JumpThreading` MIR optimization. It replaces join-then-switch control flow with direct jumps when facts learned on incoming paths prove which switch target must be taken, reducing redundant branching after GVN, const propagation, and branch simplification.

## Important APIs/Data Structures
- `JumpThreading` implements `crate::MirPass`; it is enabled at `-Zmir-opt-level >= 2`, disabled for GPU-like targets, and skipped for coroutines.
- `TOFinder` walks MIR backward and builds condition sets using `rustc_mir_dataflow::value_analysis::Map` for tracked places and values.
- `Condition` records a tracked `ValueIndex`, a `ScalarInt`, and `Polarity::{Eq, Ne}`.
- `ConditionSet` stores active conditions, fulfilled condition indices, and an `IndexVec<ConditionIndex, Vec<EdgeEffect>>`.
- `EdgeEffect::{Goto, Chain}` represents either replacing a terminator with a goto or propagating a fulfilled condition into a successor.
- `OpportunitySet` applies discovered opportunities by rewriting terminators and duplicating blocks, caching duplicates by `(BasicBlock, ConditionIndex)`.
- `MAX_COST` bounds block duplication cost through `CostChecker`.

## Control Flow
The pass first constructs condition graphs by iterating basic blocks in postorder. For each block, it imports active successor conditions as `Chain` effects, processes the terminator, then walks statements backward to translate or fulfill conditions. Assignments to constants, copies, enum discriminants, aggregates, boolean negation, equality comparisons, `Assume`, and `SwitchInt` are recognized; mutating statements flood aliasing tracked places so stale facts are dropped.

After graph construction, `simplify_conditions` propagates conditions forward across reachable predecessors so conditions fulfilled on every incoming edge are marked at the successor. `remove_costly_conditions` computes chained duplication cost from reverse postorder and clears effects whose cost reaches `MAX_COST`. Finally, `OpportunitySet::apply` starts at `START_BLOCK`, visits reachable blocks, applies `Goto` effects directly, and handles `Chain` effects by cloning successor blocks that now include the extra fulfilled condition.

## Dependencies
- MIR core types, traversal helpers, terminators, operands, rvalues, and basic block storage from `rustc_middle::mir`.
- `InterpCx<DummyMachine>` to evaluate constants, discriminants, scalar immediates, unary operations, and slice lengths.
- `Map`, `PlaceIndex`, `TrackElem`, and `ValueIndex` from MIR value analysis for place/value tracking and alias flooding.
- `CostChecker` from the same crate to estimate block duplication cost.
- `DenseBitSet`, `GrowableBitSet`, `IndexVec`, and Fx hash collections for graph state.

## Integration Points
- Declared in `lib.rs` as `mod jump_threading : JumpThreading`.
- Runs in `run_optimization_passes` after dataflow const propagation and `SimplifyConstCondition::AfterConstProp`, and before early otherwise branch and final simplification passes.
- Cooperates with later `SimplifyCfg` and unreachable propagation by creating simpler gotos and duplicated blocks with narrower successor sets.
- Respects MIR phase assumptions: it treats `FalseEdge`, `FalseUnwind`, and `Yield` as invalid during optimization.

## Risks
- Block duplication can grow MIR quickly; `MAX_COST`, loop-header avoidance, duplicate caching, and cost pruning are the main safety valves.
- The loop-header detector is heuristic and based on postorder rather than dominators, so it is conservative but not a proof of reducibility.
- Incorrect alias flooding would make conditions unsound after partial assignments or discriminant writes.
- The pass is disabled on GPU targets because duplicated calls can violate convergent-operation constraints.
- Constant and projection handling only supports cases the interpreter and value map can model; unsupported forms silently drop opportunities.

## Test/Build Signals
- MIR optimization tests should show `SwitchInt` terminators replaced by `Goto` or threaded through cloned blocks at opt level 2+.
- GPU-target builds should not run the pass.
- Coroutine MIR should remain unchanged by this pass.
- Debug/tracing output uses `tracing::instrument`, `debug!`, and `trace!` around condition construction, pruning, and application.
- Validation after optimization should catch malformed successor rewrites or invalid cloned block state.
