# Research: sources/rust/compiler/rustc_const_eval/src/check_consts/post_drop_elaboration.rs

## Purpose
This file performs a precise live-drop check for const contexts after MIR drop elaboration, when drop terminators have concrete locations and cleanup behavior.

## Important APIs/data structures
`checking_enabled` decides whether precise checking should run. `check_live_drops` creates `ConstCx`, filters non-const, skipped, or disabled bodies, and visits MIR. `CheckLiveDrops<'mir, 'tcx>` wraps a `Checker<'mir, 'tcx>`.

## Control flow
Precise checking is enabled by the `const_precise_live_drops` feature, except const-stable functions require explicit `rustc_allow_const_fn_unstable(const_precise_live_drops)` to use it. `check_live_drops` exits early for non-const bodies, `RustcDoNotConstCheck`, and disabled checking. The visitor skips cleanup blocks, walks MIR after drop elaboration, and calls `Checker::check_drop_terminator` for non-cleanup `Drop` terminators.

## Dependencies
Dependencies include HIR attributes, MIR visitor APIs, `TyCtxt`, symbols, tracing, `ConstCx`, `Checker`, and `rustc_allow_const_fn_unstable`.

## Integration points
This pass complements the main const checker in `check.rs` because drop liveness is more precise after drop elaboration. It shares `ConstCx` and `Checker` diagnostic behavior with the rest of const checking.

## Risks
Running too early would miss elaborated drop detail; running too late or under the wrong feature policy could produce unstable behavior in stable-exposed const fns. Skipping `RustcDoNotConstCheck` must remain consistent with the main checker.

## Test/build signals
Signals include const live-drop UI tests, feature-gate tests for `const_precise_live_drops`, staged API tests with `rustc_allow_const_fn_unstable`, and MIR drop elaboration regression tests.
