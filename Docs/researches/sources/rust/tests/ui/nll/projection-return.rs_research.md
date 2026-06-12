# Research: sources/rust/tests/ui/nll/projection-return.rs

## Purpose
NLL borrow-checker UI regression test focused on `projection-return`.

## Important APIs/Data Structures
1 `trait` item(s): `Foo`; 1 `impl` block(s); 2 `type` item(s): `Bar`, `Bar`; 2 `fn` item(s): `foo`, `main`. feature gates: `rustc_attrs`. Key language surfaces: associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
