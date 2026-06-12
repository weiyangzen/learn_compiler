# Research: sources/rust/compiler/rustc_mir_dataflow/src/framework/tests.rs

## Purpose

`tests.rs` unit-tests cursor seeking logic for both forward and backward analyses using a synthetic MIR body and a mock analysis with uniquely identifiable state at every effect point.

## Important APIs and Data Structures

- `mock_body` builds disconnected MIR blocks with varying statement counts and call/return terminators.
- `MockAnalysis<'tcx, D>` implements `Analysis` for any `Direction`.
- `SeekTarget` represents block entry, early effect, or after-primary effect targets.
- `test_cursor` seeks from every target to every other target and validates state.
- `backward_cursor` and `forward_cursor` instantiate the test for both directions.

## Control Flow

The mock analysis creates artificial entry sets and effect numbers. `expected_state_at_target` computes the set that should be present after replaying effects in direction order. `test_cursor` creates `Results` directly, allows unreachable blocks in debug builds, then repeatedly seeks to all combinations of targets and checks the cursor result.

## Dependencies

The file depends on MIR construction APIs, `IndexVec`, `DenseBitSet`, `DUMMY_SP`, direction markers, `Analysis`, `Results`, and `TerminatorEdges`.

## Integration Points

These tests cover `ResultsCursor`, `EffectIndex` ordering, and `Direction::apply_effects_in_range` without depending on real analyses.

## Risks

Because the body is synthetic and entry states are not produced by the solver, the test focuses on cursor replay rather than fixpoint propagation. It must be updated when MIR terminator constructors or statement variants change.

## Test and Build Signals

The direct signals are `forward_cursor` and `backward_cursor` test success. Failures usually indicate off-by-one ordering, direction reversal mistakes, or debug reachability assertion issues.
