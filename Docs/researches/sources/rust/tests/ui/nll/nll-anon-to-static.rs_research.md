# Research: sources/rust/tests/ui/nll/nll-anon-to-static.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: regression test for issue <https://github.com/rust-lang/rust/issues/46983>

## Important APIs/Data Structures
2 `fn` item(s): `foo`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises loops, method or function calls, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L4: `//~^ ERROR lifetime may not live long enough`.
