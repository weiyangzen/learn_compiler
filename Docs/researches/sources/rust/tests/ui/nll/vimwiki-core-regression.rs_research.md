# Research: sources/rust/tests/ui/nll/vimwiki-core-regression.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test from crater run for <https://github.com/rust-lang/rust/pull/98109>. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `ElementLike`; 3 `struct` item(s): `Located`, `BlockElement`, `Page`; 1 `impl` block(s); 1 `type` item(s): `Output`; 2 `fn` item(s): `index`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include standard library paths, `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
