# Research: sources/rust/tests/ui/nll/user-annotations/method-ufcs-inherent-4.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Check that inherent methods invoked with `<T>::new` style carry their annotations through to NLL in connection with method type parameters.

## Important APIs/Data Structures
1 `struct` item(s): `A`; 1 `impl` block(s); 3 `fn` item(s): `new`, `foo`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L16: `//~^ ERROR`; L17: `//~| ERROR`.
