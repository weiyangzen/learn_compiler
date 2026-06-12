# Research: sources/rust/tests/ui/delegation/generics/synth-params-ice-154780.rs

## Purpose
This UI test covers generic handling in experimental `fn_delegation` for `synth-params-ice-154780`. The file
stresses name resolution, synthetic parameters, lifetime ribs, trait method delegation, or regression behavior
around generic substitutions. Source comments add this intent: Almost original ICE with recursive delegation.
Test recursive delegations through trait. Testing impl Traits with SelfAndUserSpecified case. Test recursive
delegation through trait

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 12: reuse foo::<1, String, String> as bar;; line 14: reuse bar as bar2;; line 28: reuse foo;; line 29: reuse foo::<'a, false, (), ()> as bar;; line 35: reuse <X as Trait>::foo as foo2;
- declared items: mod test_1 (line 6), fn check (line 7), fn foo (line 8), mod test_2 (line 22), fn foo (line 23), trait Trait (line 27), struct X (line 32), impl Trait<'a, A, B> for X (line 33), fn check (line 38), mod test_3 (line 45), trait Trait (line 46), fn foo (line 47); 12 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `check`, `foo`, `foo`, `check`, `foo`, `check`, `foo`,
`check`.

## Dependencies
- nightly feature gates: `fn_delegation`

## Integration Points
- Integrated as a rustc UI test in the `delegation generics` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ run-pass`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 110 lines
