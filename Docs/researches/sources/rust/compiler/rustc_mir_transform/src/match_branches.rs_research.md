# Research: sources/rust/compiler/rustc_mir_transform/src/match_branches.rs

## Purpose
`match_branches.rs` implements `MatchBranchSimplification`, an optimization that folds `SwitchInt` arms whose target blocks contain equivalent or unifiable statements and share an identical terminator. It moves unified work into the switch block and replaces the switch with the common terminator.

## Important APIs/Data Structures
- `MatchBranchSimplification` implements `crate::MirPass`; it is enabled at `-Zmir-opt-level >= 2`.
- `SimplifyMatch` owns the `MirPatch`, switch metadata, discriminant operand/type, and an optional temporary local for reusing the discriminant.
- Unification helpers include `unify_if_equal_const`, `unify_by_eq_op`, `unify_by_int_to_int`, `unify_by_copy`, and `try_unify_stmts`.
- Candidate helpers include `candidate_match`, `candidate_assign`, `candidate_const`, `split_first_case`, `identical_stmts`, and `can_cast`.

## Control Flow
The pass scans all basic blocks and filters to `SwitchInt` terminators over copied or moved operands. Candidate switches must not target themselves, must have distinct targets, and all non-empty reachable target blocks must have the same statement count and terminator shape.

`simplify_match` first handles degenerate cases where only one reachable target remains or otherwise is unreachable, using `remove_successors_from_switch`. Otherwise it examines statement positions across all target blocks. Statements can be unified if identical, if all assign the same constant, if boolean constants can be represented by an equality/inequality comparison with the discriminant, if integer constants are casts of the discriminant, or if enum clone-like branches can become a copy of the original enum. The pass inserts any needed discriminant temporary, appends unified statements to the switch block, patches the terminator to the common terminator, applies the patch, and runs `simplify_cfg` if anything changed.

## Dependencies
- MIR patching through `crate::patch::MirPatch`.
- CFG cleanup through `super::simplify::simplify_cfg`.
- Switch pruning through `crate::unreachable_prop::remove_successors_from_switch`.
- Const evaluation helpers and layout information from `rustc_const_eval`, `rustc_middle::ty::layout`, and `ScalarInt`.
- `itertools::Itertools` for equality checks and collection.

## Integration Points
- Declared in `lib.rs` as `mod match_branches : MatchBranchSimplification`.
- Runs in `run_optimization_passes` after SSA range propagation and before dataflow const propagation.
- It benefits from GVN and simplification that make branch bodies structurally similar.
- Follow-up `simplify_cfg` removes now-unreachable target blocks and cleans the rewritten CFG.

## Risks
- The optimization can reduce debuggability, so it is gated to opt level 2+.
- Statement unification must preserve retag semantics conservatively; inserted `Use` statements use `WithRetag::No` when original modes are not all known.
- `unify_by_copy` introduces copy-based transformations only for the first statement and stable-offset destinations to avoid overlapping assignment and new dereference hazards.
- Integer cast folding depends on layout sizes and signedness; unsupported types are rejected.
- Candidate matching requires target terminators to be identical, limiting opportunities but preserving semantics.

## Test/Build Signals
- MIR opt tests should show switch arms with identical bodies folded into the switch predecessor.
- Tests should cover bool comparison folding, int-to-int discriminant casts, enum copy simplification, unreachable otherwise arms, and non-distinct/self-target rejection.
- `simplify_cfg` should remove dead arm blocks after successful transformation.
- Opt level below 2 should not run the pass.
