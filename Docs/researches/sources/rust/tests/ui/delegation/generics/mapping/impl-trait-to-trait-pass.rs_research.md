# Research: sources/rust/tests/ui/delegation/generics/mapping/impl-trait-to-trait-pass.rs

## Purpose
This UI test covers the experimental `fn_delegation` generic argument mapping case named `impl-trait-to-trait-
pass`. It checks how `reuse` maps lifetimes, type parameters, const parameters, predicates, and sometimes
`impl Trait` between the delegee and the generated delegated item in this mapping scenario. Source comments
add this intent: This is one of the mapping tests, which tests mapping of delegee parent and child generic
params, whose main goal is to create cases with different number of lifetimes/types/consts in delegee child
and parent; and in delegation parent if applicable. At some tests predicates are

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 34: reuse Trait1::<T>::foo { &self.0 }; line 59: reuse Trait::foo { &self.0 }; line 83: reuse Trait::<'a, 'b, 'static, A, String, bool>::foo { &self.0 }; line 108: reuse Trait::<'a, 'b, 'static, A, String, bool>::foo { &self.0 }; line 133: reuse Trait::<A, String, bool>::foo { &self.0 }
- declared items: mod test_1 (line 15), trait Trait0 (line 16), trait Trait1 (line 18), fn foo (line 19), struct F (line 27), impl Trait1<T> for F (line 28), struct S (line 31), impl Trait1<T> for S<'a, 'b, 'c, A, B> (line 33), impl Trait0 for u16 (line 37), fn check (line 39), mod test_2 (line 47), trait Trait (line 48); 63 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `foo`,
`check`, `foo`, `check`, `foo`, `check`, `foo`, `check`.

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
- source size signal: 248 lines
