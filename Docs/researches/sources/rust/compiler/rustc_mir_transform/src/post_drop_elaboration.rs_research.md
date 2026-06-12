# Research: sources/rust/compiler/rustc_mir_transform/src/post_drop_elaboration.rs

## Purpose
This file defines the `CheckLiveDrops` MIR lint, a post-drop-elaboration const-checking hook that verifies live-drop rules after MIR drop elaboration.

## Important APIs/Data Structures
The only public local type is `CheckLiveDrops`, implementing `MirLint<'tcx>`. Its `run_lint` method receives immutable `Body<'tcx>` and `TyCtxt<'tcx>`.

## Control Flow
The lint does not perform local traversal. `run_lint` delegates directly to `rustc_const_eval::check_consts::post_drop_elaboration::check_live_drops(tcx, body)`.

## Dependencies
It depends on const-eval check infrastructure, MIR `Body`, `TyCtxt`, and the crate's `MirLint` trait.

## Integration Points
`CheckLiveDrops` is meant to be wrapped by `pass_manager::Lint` and placed after drop elaboration in MIR pass sequences. It validates const-checking invariants once high-level `Drop` terminators have been expanded.

## Risks
All substantive logic lives in `rustc_const_eval`; this adapter can still be misplaced in the pass pipeline. Running too early or too late would inspect MIR under the wrong drop invariants.

## Test/Build Signals
Relevant signals are const-checking UI tests, `-Zlint-mir`, and MIR validation after drop elaboration. Failures are expected to surface as const-eval or lint diagnostics rather than transform changes.
