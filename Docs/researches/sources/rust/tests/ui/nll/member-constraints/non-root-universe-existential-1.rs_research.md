# Research: sources/rust/tests/ui/nll/member-constraints/non-root-universe-existential-1.rs

## Purpose
NLL member-constraint and universe UI test. Source comments identify this as: This defines the RPIT to `&'unconstrained_b ()`, an inference variable which is in a higher universe as gets created inside of the binder of `F: for<'a> Proj<'a>`. This previously caused us to not apply member constraints. This was unnecessary. It is totally acceptable for member regions

## Important APIs/Data Structures
1 `trait` item(s): `Proj`; 1 `impl` block(s); 2 `type` item(s): `Assoc`, `Assoc`; 3 `fn` item(s): `is_proj`, `define`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ check-pass`; `@ revisions: current next`; `@ ignore-compare-mode-next-solver (explicit revisions)`; `@[next] compile-flags: -Znext-solver`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
