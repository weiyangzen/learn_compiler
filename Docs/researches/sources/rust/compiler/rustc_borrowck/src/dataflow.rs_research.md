# Research: sources/rust/compiler/rustc_borrowck/src/dataflow.rs

## Purpose

This file defines the borrow-checker-facing dataflow layer. It combines three independently computed dataflow analyses into `Borrowck`: active borrows, maybe-uninitialized places, and ever-initialized places. The top-level `Borrowck` analysis is intentionally unusual: it implements the `rustc_mir_dataflow::Analysis` trait so clients can drive statement and terminator effects through one domain, but its fixpoint methods are unreachable because the three component analyses are computed separately and then composed.

The file also owns the `Borrows` analysis, which tracks which MIR `Rvalue::Ref`/`Rvalue::Reborrow` loans are in scope at each program point. It precomputes where loans leave scope, generates loans at reservation locations, and kills loans when their region ends, their local dies, or an overwrite definitely conflicts with the borrowed place.

## Important APIs/Data Structures

- `Borrowck<'a, 'tcx>` groups `Borrows`, `MaybeUninitializedPlaces`, and `EverInitializedPlaces`.
- `BorrowckDomain` stores the transient state for the combined analysis: `borrows`, `uninits`, and `ever_inits`.
- `BorrowIndex` is a compact newtype index for individual borrows in bitsets.
- `Borrows<'a, 'tcx>` stores `TyCtxt`, the MIR `Body`, a `BorrowSet`, and a map from `Location` to borrows that go out of scope there.
- `BorrowsDomain = MixedBitSet<BorrowIndex>` is the active-loan set.
- `calculate_borrows_out_of_scope_at_location` is public for unstable external borrowck consumers and delegates to the non-Polonius precomputer.
- `OutOfScopePrecomputer` uses `RegionInferenceContext::first_non_contained_inclusive` to find the first statement where a borrow region no longer contains a point.
- `PoloniusOutOfScopePrecomputer` uses `RegionInferenceContext::is_loan_live_at` to find where a loan is no longer contained in any live reachable region under the in-tree Polonius model.

## Control Flow

`Borrowck` forwards every early and primary statement/terminator effect to each component analysis. Its `initialize_start_block`, `apply_call_return_effect`, and domain `join` are unreachable because `iterate_to_fixpoint` is not supposed to run on the composed analysis.

`Borrows::new` chooses the out-of-scope precomputation strategy based on `tcx.sess.opts.unstable_opts.polonius.is_next_enabled()`. The classic path iterates every borrow in the `BorrowSet`, starts at the borrow reservation location, checks the issuing block from the reservation statement through the terminator point, then traverses reachable successor blocks until it finds the first non-contained location in each path. The Polonius path performs a similar CFG walk but tests per-location loan liveness instead of region containment.

The `Borrows` dataflow effects are forward:

- `bottom_value` starts with no active borrows.
- Early statement and terminator effects kill loans that the precompute map says are out of scope on entry to the current `Location`.
- Primary assignment effects generate a new loan for `Ref` or `Reborrow` rvalues unless the borrowed place should be ignored, then kill borrows invalidated by assigning to the left-hand side.
- `StorageDead` kills borrows of the dead local.
- Inline assembly outputs and inout operands kill conflicting borrows of their output places.

`kill_borrows_on_place` first narrows candidates through `BorrowSet::local_map`. Whole-local overwrites kill all non-static-reference borrows of that local as an optimization. Projected overwrites call `places_conflict` with `PlaceConflictBias::NoOverlap`, killing only borrows that definitely overlap.

## Dependencies

This file depends heavily on MIR dataflow traits and domains from `rustc_mir_dataflow`, MIR structures from `rustc_middle::mir`, compact bitsets from `rustc_index`, and the borrow-checker internals `BorrowSet`, `PlaceExt`, `RegionInferenceContext`, and `places_conflict`. The `MaybeUninitializedPlaces` and `EverInitializedPlaces` analyses are imported from `rustc_mir_dataflow::impls`, while loan scope decisions rely on region inference results provided by the borrow checker.

## Integration Points

The analysis is integrated into MIR borrow checking wherever active loans, initialization, and ever-initialization must be queried together at statement boundaries. `BorrowSet` supplies the authoritative mapping from reservation locations to `BorrowIndex` values and from locals to borrow candidates. `RegionInferenceContext` supplies the NLL/Polonius lifetime frontier used to decide when loans die. External unstable consumers can call `calculate_borrows_out_of_scope_at_location` directly, which makes its behavior part of an exposed diagnostic/analysis surface even though it is not stable.

## Risks

The largest correctness risk is the precise timing of loan kills versus loan generation. The code deliberately kills out-of-scope loans in early effects before statement or terminator primary effects so a new loan introduced at the same location can still be generated. Reordering this would silently change active-loan states.

The conflict-kill optimization for whole locals must preserve static-reference exceptions. The projected-place path uses `NoOverlap`, so it kills only definitely conflicting loans; changing the bias could make the analysis either overkill loans or retain invalid ones. The Polonius and non-Polonius precomputers must remain behaviorally aligned enough for diagnostics and checking expectations, even though they use different lifetime models. CFG traversal also depends on clearing `visited` after each loan; stale visited state would under-approximate kill locations.

## Test/Build Signals

Important build signals are successful compilation of `rustc_borrowck` against the `rustc_mir_dataflow::Analysis` trait and MIR enum changes. Any new MIR statement or terminator kind that writes a place may require an explicit effect here.

Relevant test signals are borrowck/NLL UI tests that cover loan invalidation by assignment, `StorageDead`, inline assembly outputs, two-phase borrow reservation/activation behavior, Polonius-enabled runs, and cases where a loan dies at the same location another loan is created. Debug output from `DebugWithContext` is also a signal for dataflow graph dumps and should remain readable when domain fields change.
