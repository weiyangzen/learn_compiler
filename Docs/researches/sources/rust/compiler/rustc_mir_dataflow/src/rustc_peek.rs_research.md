# Research: sources/rust/compiler/rustc_mir_dataflow/src/rustc_peek.rs

## Purpose

`rustc_peek.rs` implements a compiler-internal sanity-check hook for MIR dataflow UI tests. It detects `rustc_peek` intrinsic calls and verifies that selected analysis bits are set at the requested location.

## Important APIs and Data Structures

- `sanity_check` dispatches analyses based on `#[rustc_mir]` attributes.
- `sanity_check_via_rustc_peek` scans MIR for `rustc_peek` calls and checks analysis state.
- `PeekCallKind::{ByVal, ByRef}` and `PeekCall` describe the intrinsic argument form.
- `RustcPeekAt` abstracts how an analysis checks a place against its domain.
- Generic `RustcPeekAt` support handles move-path analyses; a specialized impl handles `MaybeLiveLocals`.

## Control Flow

`sanity_check` looks for `RustcMir` attributes, gathers `MoveData`, runs requested maybe-init, maybe-uninit, or liveness analyses to fixpoint, then hands a cursor to `sanity_check_via_rustc_peek`. The checker finds terminator calls to the `rustc_peek` intrinsic, locates the preceding assignment to the temporary argument, interprets either `&_place` or by-value place assignment, seeks to before the assignment primary effect, and asks the analysis to verify the bit. Requested stop-after-dataflow emits a fatal diagnostic.

## Dependencies

The file depends on HIR attribute lookup, MIR bodies and terminators, type context, intrinsic symbols, diagnostics from `errors.rs`, `MoveData`, move-path lookup, `ResultsCursor`, `Analysis`, `JoinSemiLattice`, and `BitSetExt`.

## Integration Points

This module connects UI tests annotated with `#[rustc_mir]` to concrete analyses in `impls`. It is not a general user-facing API; it exists to make compiler tests observe internal dataflow states.

## Risks

The checker assumes the MIR call argument is assigned to a local temporary immediately in a discoverable statement. It rejects peeks at untracked move paths or non-local liveness places. Seeking before the assignment primary effect is intentional; changing this point changes test meaning.

## Test and Build Signals

Signals are UI tests using `rustc_peek`, expected diagnostics such as bit-not-set or argument-untracked, and successful fatal stopping for stop-after-dataflow. Build signals include intrinsic and attribute API changes.
