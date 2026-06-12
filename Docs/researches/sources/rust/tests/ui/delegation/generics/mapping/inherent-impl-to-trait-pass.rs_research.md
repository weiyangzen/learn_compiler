# Research: sources/rust/tests/ui/delegation/generics/mapping/inherent-impl-to-trait-pass.rs

## Purpose
This UI test covers the experimental `fn_delegation` generic argument mapping case named `inherent-impl-to-
trait-pass`. It checks how `reuse` maps lifetimes, type parameters, const parameters, predicates, and
sometimes `impl Trait` between the delegee and the generated delegated item in this mapping scenario. Source
comments add this intent: This is one of the mapping tests, which tests mapping of delegee parent and child
generic params, whose main goal is to create cases with different number of lifetimes/types/consts in delegee
child and parent; and in delegation parent if applicable. At some tests predicates are

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 26: reuse Trait::<String>::foo { &self.0 }; line 49: reuse Trait::<'a, 'b, String, true>::foo { &self.0 }; line 72: reuse Trait::<'a, 'b>::foo { &self.0 }; line 95: reuse Trait::foo { &self.0 }; line 118: reuse Trait::foo::<'a, 'b> { &self.0 }
- declared items: mod test_1 (line 15), trait Trait (line 16), fn foo (line 17), struct F (line 20), impl Trait<T> for F (line 21), struct S (line 24), impl S<'a, 'b, 'c, A, B> (line 25), fn check (line 29), mod test_2 (line 38), trait Trait (line 39), fn foo (line 40), struct F (line 43); 61 more declarations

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
- source size signal: 231 lines
