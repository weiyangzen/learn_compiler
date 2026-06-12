# Research: sources/rust/tests/ui/nll/user-annotations/constant-in-expr-trait-item-1.rs

## Purpose
NLL user-annotation and MIR type-checking UI test focused on `constant-in-expr-trait-item-1`.

## Important APIs/Data Structures
1 `trait` item(s): `Foo`; 1 `impl` block(s); 2 `const` item(s): `C`, `C`; 2 `fn` item(s): `foo`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L10: `//~ ERROR`.
