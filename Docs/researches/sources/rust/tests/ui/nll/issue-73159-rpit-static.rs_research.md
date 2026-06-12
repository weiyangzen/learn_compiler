# Research: sources/rust/tests/ui/nll/issue-73159-rpit-static.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test for issue #73159 Tests thar we don't suggest replacing 'a with 'static'

## Important APIs/Data Structures
1 `struct` item(s): `Foo`; 1 `impl` block(s); 2 `fn` item(s): `make_it`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L9: `//~^ ERROR: captures lifetime that does not appear in bounds`.
