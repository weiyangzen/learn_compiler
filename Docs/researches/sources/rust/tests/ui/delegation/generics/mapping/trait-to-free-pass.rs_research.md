# Research: sources/rust/tests/ui/delegation/generics/mapping/trait-to-free-pass.rs

## Purpose
This UI test covers the experimental `fn_delegation` generic argument mapping case named `trait-to-free-pass`.
It checks how `reuse` maps lifetimes, type parameters, const parameters, predicates, and sometimes `impl
Trait` between the delegee and the generated delegated item in this mapping scenario. Source comments add this
intent: This is one of the mapping tests, which tests mapping of delegee parent and child generic params,
whose main goal is to create cases with different number of lifetimes/types/consts in delegee child and
parent; and in delegation parent if applicable. At some tests predicates are

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 18: reuse foo;; line 19: reuse foo::<'static, 'static, i32, String, 1> as bar;; line 37: reuse foo;; line 38: reuse foo::<i32, String, 1> as bar;; line 54: reuse foo;
- declared items: mod test_1 (line 13), fn foo (line 14), trait Trait (line 17), impl Trait<'static, i32, i32, i32, 1> for u32 (line 22), fn check (line 23), mod test_2 (line 33), fn foo (line 34), trait Trait (line 36), impl Trait<'static, i32, i32, i32, 1> for u32 (line 41), fn check (line 42), mod test_3 (line 50), fn foo (line 51); 24 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `foo`,
`check`, `foo`, `check`, `foo`, `check`, `foo`, `check`.

## Dependencies
- nightly feature gates: `fn_delegation`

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
- source size signal: 135 lines
