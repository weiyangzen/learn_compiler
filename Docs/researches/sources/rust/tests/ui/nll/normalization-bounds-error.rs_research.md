# Research: sources/rust/tests/ui/nll/normalization-bounds-error.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Check that we error when a bound from the impl is not satisfied when normalizing an associated type. It stresses normalization while computing NLL region constraints and diagnostics.

## Important APIs/Data Structures
1 `trait` item(s): `Visitor`; 1 `impl` block(s); 2 `type` item(s): `Value`, `Value`; 2 `fn` item(s): `visit_seq`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L13: `//~^ ERROR lifetime may not live long enough`; L14: `//~| ERROR cannot infer`.
