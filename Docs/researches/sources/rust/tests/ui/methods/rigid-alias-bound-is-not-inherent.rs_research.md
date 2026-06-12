# Research: sources/rust/tests/ui/methods/rigid-alias-bound-is-not-inherent.rs

## Purpose
- This test covers trait-driven method resolution with bounds, projections, object receivers, or alias-like self types.
- Source comments emphasize: See the code below. We were using `DeepRejectCtxt` to ensure that `assemble_inherent_candidates_from_param` did not rely on the param-env being eagerly normalized. Since aliases unify with all
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `method`, `foo`, `main`.
- Traits: `Trait1`, `Trait2`, `Other`.
- Impl blocks under test: `impl Trait2 for T`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Imports include `std::ops::Deref`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.
- Revision and `cfg` handling make this one source contribute multiple expected outcomes to compiletest.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- The compile flags are `-Znext-solver`, which are part of the behavior under test.
- Revision directives run the same source under these configurations: `current next`.
- Target or environment filters constrain where this test is meaningful: `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- Inline annotations expect diagnostics including `ERROR multiple applicable items in scope`.
