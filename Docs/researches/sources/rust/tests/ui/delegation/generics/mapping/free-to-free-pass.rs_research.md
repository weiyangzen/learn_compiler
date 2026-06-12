# Research: sources/rust/tests/ui/delegation/generics/mapping/free-to-free-pass.rs

## Purpose
This UI test covers the experimental `fn_delegation` generic argument mapping case named `free-to-free-pass`.
It checks how `reuse` maps lifetimes, type parameters, const parameters, predicates, and sometimes `impl
Trait` between the delegee and the generated delegated item in this mapping scenario. Source comments add this
intent: This is one of the mapping tests, which tests mapping of delegee parent and child generic params,
whose main goal is to create cases with different number of lifetimes/types/consts in delegee child and
parent; and in delegation parent if applicable. At some tests predicates are

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 31: reuse foo as bar;; line 34: reuse foo::<'static, 'static, usize, String, 132> as bar1;; line 46: reuse foo as bar;; line 57: reuse foo as bar;; line 69: reuse foo as bar;
- declared items: mod test_1 (line 13), trait Bound1 (line 14), trait Bound2 (line 15), trait Bound3 (line 16), struct X (line 18), impl Bound1 for X (line 20), impl Bound2 for X (line 21), impl Bound3 for X (line 22), fn foo (line 24), fn check (line 30), mod test_2 (line 42), fn foo (line 43); 23 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `foo`, `check`, `foo`, `check`, `foo`, `check`, `foo`,
`check`.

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
- source size signal: 146 lines
