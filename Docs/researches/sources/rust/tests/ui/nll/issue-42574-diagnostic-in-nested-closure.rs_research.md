# Research: sources/rust/tests/ui/nll/issue-42574-diagnostic-in-nested-closure.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: This test illustrates a case where full NLL (enabled by the feature switch below) produces superior diagnostics to the NLL-migrate mode. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
2 `fn` item(s): `doit`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, closures/coroutines.

## Control Flow
The test exercises closures, method or function calls, borrows/reborrows, generic or HRTB bounds, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
Compiletest directives: `@ edition:2015..2021`. Inline compiletest diagnostics include 2 error. Representative markers: L8: `//~^ ERROR lifetime may not live long enough`; L9: `//~| ERROR `data` does not live long enough`.
