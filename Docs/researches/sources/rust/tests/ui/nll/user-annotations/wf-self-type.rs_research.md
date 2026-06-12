# Research: sources/rust/tests/ui/nll/user-annotations/wf-self-type.rs

## Purpose
NLL user-annotation and MIR type-checking UI test focused on `wf-self-type`.

## Important APIs/Data Structures
1 `struct` item(s): `Foo`; 1 `impl` block(s); 3 `fn` item(s): `xmute`, `foo`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises method or function calls, borrows/reborrows, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L10: `//~ ERROR lifetime may not live long enough`.
