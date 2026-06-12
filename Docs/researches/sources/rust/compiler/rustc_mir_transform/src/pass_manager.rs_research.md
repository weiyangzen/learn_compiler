# Research: sources/rust/compiler/rustc_mir_transform/src/pass_manager.rs

## Purpose
`pass_manager.rs` defines the MIR pass and lint interfaces and runs pass pipelines with feature gating, dumping, profiling, validation, linting, phase transitions, pass override handling, and optimization bisection.

## Important APIs/Data Structures
Core traits are `MirPass<'tcx>` and `MirLint<'tcx>`. `Lint<T>` adapts lints into required non-dumping passes. `WithMinOptLevel<T>` wraps passes behind a minimum MIR opt level. `Optimizations` controls suppression of non-required passes. Helper functions include `run_passes`, `run_passes_no_validate`, `should_run_pass`, `validate_body`, and `dump_mir_for_phase_change`.

## Control Flow
`run_passes_inner` checks `-Zmir-enable-passes` names against `PASS_NAMES`, optionally validates declared pass names in debug builds, skips bodies marked `should_skip`, and loops over passes. For each pass it checks enablement/suppression, opt-bisect limits, dumps before/after MIR when enabled, profiles `run_pass`, then optionally validates and lints. After all passes it applies the requested `MirPhase` transition and performs phase-change dumping/validation.

## Dependencies
It depends on `rustc_middle::mir::{Body, MirDumper, MirPhase, RuntimePhase}`, session unstable options, profiler APIs, diagnostics in `errors`, `validate::Validator`, and `lint_body`.

## Integration Points
Every MIR transform in this crate implements `MirPass` or `MirLint` and is orchestrated here. Shim generation and normal MIR pipelines both call into these helpers.

## Risks
Incorrect `is_required`, override, or suppression behavior can make `#[optimize(none)]` unsound or ignore user debugging flags. Phase ordering mistakes panic or validate the body under the wrong invariants. Profiling name leakage is deliberate through leaked strings.

## Test/Build Signals
Signals include `-Zvalidate-mir`, `-Zlint-mir`, MIR dump output, `-Zmir-enable-passes`, unknown-pass diagnostics, `-Zmir-opt-bisect-limit`, and debug builds checking all used passes are declared.
