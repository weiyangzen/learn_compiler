# Research: sources/rust/tests/ui/nll/user-annotations/normalizing-user-annotation.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Regression test for <https://github.com/rust-lang/rust/issues/141708>. See description in there; this has to do with fundamental limitations to the old trait solver surrounding higher-ranked aliases with infer vars. This always worked in the new trait solver, but I added a revision just for good measure.

## Important APIs/Data Structures
1 `trait` item(s): `Foo`; 2 `impl` block(s); 3 `type` item(s): `Assoc`, `Assoc`, `Assoc`; 2 `fn` item(s): `foo`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters, pattern destructuring.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ check-pass`; `@ revisions: current next`; `@ ignore-compare-mode-next-solver (explicit revisions)`; `@[next] compile-flags: -Znext-solver`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
