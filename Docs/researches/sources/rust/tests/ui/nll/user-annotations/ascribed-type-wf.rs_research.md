# Research: sources/rust/tests/ui/nll/user-annotations/ascribed-type-wf.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Regression test for #101350.

## Important APIs/Data Structures
1 `trait` item(s): `Trait`; 1 `impl` block(s); 2 `type` item(s): `Ty`, `Ty`; 2 `fn` item(s): `extend`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
Compiletest directives: `@ check-fail`. Inline compiletest diagnostics include 1 error. Representative markers: L14: `//~^ ERROR lifetime may not live long enough`.
