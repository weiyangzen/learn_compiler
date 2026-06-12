# Research: sources/rust/tests/ui/nll/issue-22323-temp-destruction.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: rust-lang/rust#22323: regression test demonstrating that NLL precisely tracks temporary destruction order.

## Important APIs/Data Structures
3 `struct` item(s): `Value`, `Borrowed`, `Guard`; 3 `impl` block(s); 4 `fn` item(s): `main`, `construct`, `borrow`, `consume_borrowed`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, generic or HRTB bounds.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
