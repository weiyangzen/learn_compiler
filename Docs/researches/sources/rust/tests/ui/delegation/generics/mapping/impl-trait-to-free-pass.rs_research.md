# Research: sources/rust/tests/ui/delegation/generics/mapping/impl-trait-to-free-pass.rs

## Purpose
This UI test covers the experimental `fn_delegation` generic argument mapping case named `impl-trait-to-free-
pass`. It checks how `reuse` maps lifetimes, type parameters, const parameters, predicates, and sometimes
`impl Trait` between the delegee and the generated delegated item in this mapping scenario. Source comments
add this intent: This is one of the mapping tests, which tests mapping of delegee parent and child generic
params, whose main goal is to create cases with different number of lifetimes/types/consts in delegee child
and parent; and in delegation parent if applicable. At some tests predicates are

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 33: reuse to_reuse::foo;; line 34: reuse to_reuse::bar;; line 36: reuse to_reuse::foo::<'a, 'c, A, String, 322> as oof;; line 37: reuse to_reuse::bar::<'a, 'c, A, B, 223> as rab;; line 69: reuse to_reuse::foo;
- declared items: mod test_1 (line 14), mod to_reuse (line 15), fn foo (line 16), fn bar (line 17), trait Trait (line 20), fn foo (line 21), fn bar (line 22), fn oof (line 23), fn rab (line 24), struct X (line 28), type XX (line 30), impl Trait<'a, 'b, 'c, A, B, N> for XX (line 32); 79 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `foo`,
`bar`, `foo`, `bar`, `oof`, `rab`, `check`, `foo`.

## Dependencies
- nightly feature gates: `fn_delegation`
- crate lint/config attrs: `allow(late_bound_lifetime_arguments)`

## Integration Points
- Integrated as a rustc UI test in the `delegation generics mapping` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ run-pass`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 262 lines
