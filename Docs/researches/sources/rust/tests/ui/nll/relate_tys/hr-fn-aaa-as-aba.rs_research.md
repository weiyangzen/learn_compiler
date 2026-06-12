# Research: sources/rust/tests/ui/nll/relate_tys/hr-fn-aaa-as-aba.rs

## Purpose
NLL type-relation, HRTB, and universe UI test. Source comments identify this as: Test that the NLL `relate_tys` code correctly deduces that a function returning either argument CANNOT be upcast to one that returns always its first argument. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
4 `fn` item(s): `make_it`, `foo`, `bar`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, generic or HRTB bounds.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zno-leak-check`. Inline compiletest diagnostics include 2 error. Representative markers: L13: `//~^ ERROR mismatched types [E0308]`; L21: `//~^ ERROR mismatched types [E0308]`.
