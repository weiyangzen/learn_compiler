# Research: sources/rust/compiler/rustc_mir_transform/src/ssa_range_prop.rs

## Purpose
This file implements `SsaRangePropagation`, a MIR optimization that tracks known scalar ranges for SSA places and replaces operands with constants when a range collapses to one value. It learns facts from `Assume`, `Assert`, and small `SwitchInt` terminators.

## Important APIs and Data Structures
`SsaRangePropagation` is a `MirPass` enabled above MIR optimization level 1. `RangeSet` is the mutating visitor that owns `TyCtxt`, `TypingEnv`, a borrowed `SsaLocals`, local declarations, dominators, known ranges, and a bitset of blocks with a single predecessor.

Ranges are stored as `FxHashMap<Place<'tcx>, Vec<(Location, WrappingRange)>>`. `insert_range` records a fact at a location, `get_range` finds a dominating range, `try_as_constant` converts singleton ranges into `ConstOperand`, and `is_ssa` restricts facts to SSA locals with stable projections.

## Control Flow
`run_pass` builds SSA facts, clones dominators because the body is mutated, creates `RangeSet`, and visits blocks in reverse postorder. Operand visits attempt constant replacement before range facts from later statements are considered.

`visit_statement` treats `Assume(place)` as proving the bool-like operand is true at the next statement. `visit_terminator` treats successful `Assert` edges as proving the asserted condition equals `expected` if the terminator strictly dominates the target. For `SwitchInt`, it records exact values on uniquely targeted successor blocks, bounded to small switches, and can infer the otherwise bool value when one bool case is explicit.

## Dependencies
The pass depends on `crate::ssa::SsaLocals`, MIR mutation via `MutVisitor`, CFG dominators, `WrappingRange`, `Scalar`, `ConstValue`, and local type/layout queries. It relies on `SwitchTargets`, `TerminatorKind`, and statement intrinsic forms from MIR.

## Integration Points
This pass integrates in the MIR optimization pipeline and consumes SSA facts produced by `ssa.rs`. It adds no new CFG edges but mutates operands to constants, enabling later simplification, constant propagation, or branch cleanup passes. Facts inserted here also align with assumptions added by unreachable-switch cleanup.

## Risks
`get_range` picks the first dominating fact instead of intersecting all valid ranges, so it is intentionally conservative and may miss opportunities. Range facts are keyed by `Place`, so only stable-offset SSA places are trusted. Switch handling skips larger switches and duplicate-target cases to avoid compile-time cost and ambiguous unions. Incorrect dominance or predecessor assumptions could cause unsound constant replacement.

## Test and Build Signals
Tests should cover `Assume`, `Assert`, `SwitchInt`, otherwise bool inference, duplicate targets, and projections that are not stable offsets. Good build signals include MIR opt diffs showing constant operands after range propagation and no verifier failures after later simplification passes.
