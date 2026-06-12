# Research: sources/rust/tests/ui/nll/user-annotations/normalization.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Test that we enforce a `&'static` requirement that is only visible after normalization. It stresses normalization while computing NLL region constraints and diagnostics.

## Important APIs/Data Structures
1 `trait` item(s): `Foo`; 2 `impl` block(s); 1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L10: `//~ ERROR`; L13: `//~ ERROR`.
