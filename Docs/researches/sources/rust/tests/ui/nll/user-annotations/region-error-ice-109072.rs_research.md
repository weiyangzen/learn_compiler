# Research: sources/rust/tests/ui/nll/user-annotations/region-error-ice-109072.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Regression test for #109072. Check that we don't ICE when canonicalizing user annotation.

## Important APIs/Data Structures
1 `trait` item(s): `Lt`; 1 `impl` block(s); 2 `type` item(s): `T`, `T`; 1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L8: `//~ ERROR undeclared lifetime`; L9: `//~ ERROR undeclared lifetime`.
