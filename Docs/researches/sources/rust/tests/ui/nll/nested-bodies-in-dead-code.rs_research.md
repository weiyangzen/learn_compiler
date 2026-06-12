# Research: sources/rust/tests/ui/nll/nested-bodies-in-dead-code.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test for #140583. We want to borrowck nested bodies even if they are in dead code. While not necessary for soundness, it is desirable to error in such cases.

## Important APIs/Data Structures
1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, closures/coroutines.

## Control Flow
The test exercises `if`/conditional branches, loops, early `return` paths, closures, method or function calls, moves/assignments, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
Compiletest directives: `@ edition: 2024`. Inline compiletest diagnostics include 4 error. Representative markers: L10: `//~^ ERROR lifetime may not live long enough`; L15: `//~^ ERROR `temp` does not live long enough`; L21: `//~^ ERROR `temp` does not live long enough`; L26: `//~^ ERROR `temp` does not live long enough`.
