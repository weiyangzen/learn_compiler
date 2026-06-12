# Research: sources/rust/tests/ui/nll/polonius/location-insensitive-scopes-issue-116657.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: This is a non-regression test for issue #116657, where NLL and `-Zpolonius=next` computed different loan scopes when a member constraint was not ultimately applied. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
2 `trait` item(s): `Callable`, `PlusOne`; 2 `impl` block(s); 2 `type` item(s): `Output`, `Output`; 3 `fn` item(s): `call`, `test`, `main`. feature gates: `impl_trait_in_assoc_type`. Key language surfaces: lifetimes, mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ revisions: nll polonius`; `@ [polonius] compile-flags: -Zpolonius=next`. Inline compiletest diagnostics include 6 error. Representative markers: L19: `//[nll]~^ ERROR not all trait items implemented`; L20: `//[polonius]~^^ ERROR not all trait items implemented`; L23: `//[nll]~^ ERROR unconstrained opaque type`; L24: `//[polonius]~^^ ERROR unconstrained opaque type`. Additional markers continue through the file.
