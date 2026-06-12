# Research: sources/rust/tests/ui/delegation/generics/mapping/free-to-trait-pass.rs

## Purpose
This UI test covers the experimental `fn_delegation` generic argument mapping case named `free-to-trait-pass`.
It checks how `reuse` maps lifetimes, type parameters, const parameters, predicates, and sometimes `impl
Trait` between the delegee and the generated delegated item in this mapping scenario. Source comments add this
intent: This is one of the mapping tests, which tests mapping of delegee parent and child generic params,
whose main goal is to create cases with different number of lifetimes/types/consts in delegee child and
parent; and in delegation parent if applicable. At some tests predicates are

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 22: reuse Trait::foo as bar;; line 27: reuse Trait::foo as bar;; line 45: reuse Trait::<'static, i32, 1>::foo as bar;; line 61: reuse Trait::foo::<'static, i32, true> as bar;; line 77: reuse Trait::foo::<'static, i32, true> as bar;
- declared items: mod test_1 (line 13), trait Trait (line 14), fn foo (line 15), impl Trait<'static, 'static, 'static, i32, 1> for u8 (line 18), fn check (line 20), fn no_ctx (line 21), fn with_ctx (line 26), mod test_2 (line 37), trait Trait (line 38), fn foo (line 39), impl Trait<'static, i32, 1> for u8 (line 42), fn check (line 44); 58 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `foo`,
`check`, `no_ctx`, `with_ctx`, `foo`, `check`, `foo`, `check`.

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
- source size signal: 246 lines
