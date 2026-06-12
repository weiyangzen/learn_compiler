# Research: sources/rust/tests/ui/nll/issue-69114-static-ty.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Check that borrowck ensures that `static` items have the expected type.

## Important APIs/Data Structures
1 `static` item(s): `FOO`; 1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L8: `//~^ ERROR does not live long enough`.
