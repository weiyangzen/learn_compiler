# Research: sources/rust/tests/ui/nll/issue-98589-closures-relate-named-regions.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test for #98589. Previously, named lifetime `'a` that appears in the closure was unrelated to `'a` that appears in the parent function iff `'a` is early-bound. This made the following tests pass borrowck. The bound `'a: 'a` ensures that `'a` is early-bound.

## Important APIs/Data Structures
6 `fn` item(s): `test_early_early`, `test_early_late`, `test_late_late`, `test_early_type`, `test_late_type`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
Compiletest directives: `@ check-fail`. Inline compiletest diagnostics include 5 error. Representative markers: L11: `//~^ ERROR lifetime may not live long enough`; L16: `//~^ ERROR lifetime may not live long enough`; L22: `//~^ ERROR lifetime may not live long enough`; L27: `//~^ ERROR the parameter type `T` may not live long enough`. Additional markers continue through the file.
