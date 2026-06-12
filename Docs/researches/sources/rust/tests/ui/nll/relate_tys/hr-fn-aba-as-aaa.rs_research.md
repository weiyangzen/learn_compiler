# Research: sources/rust/tests/ui/nll/relate_tys/hr-fn-aba-as-aaa.rs

## Purpose
NLL type-relation, HRTB, and universe UI test. Source comments identify this as: Test that the NLL `relate_tys` code correctly deduces that a function returning always its first argument can be upcast to one that returns either first or second argument.

## Important APIs/Data Structures
2 `fn` item(s): `make_it`, `main`. lint attributes: `allow(dropping_copy_types)`. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, generic or HRTB bounds.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ check-pass`; `@ compile-flags:-Zno-leak-check`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
