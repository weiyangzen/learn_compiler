# Research: sources/rust/tests/ui/delegation/generics/mapping/trait-to-trait-pass.rs

## Purpose
This UI test covers the experimental `fn_delegation` generic argument mapping case named `trait-to-trait-
pass`. It checks how `reuse` maps lifetimes, type parameters, const parameters, predicates, and sometimes
`impl Trait` between the delegee and the generated delegated item in this mapping scenario. Source comments
add this intent: This is one of the mapping tests, which tests mapping of delegee parent and child generic
params, whose main goal is to create cases with different number of lifetimes/types/consts in delegee child
and parent; and in delegation parent if applicable. At some tests predicates are

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 27: reuse Trait::<'static, 'static, 'static, i32>::foo as bar1 { Self::get() }; line 28: reuse Trait::<'static, 'static, 'static, i32>::foo::<'static, String, false> as bar2 {; line 32: reuse Trait::<'static, 'static, 'static, i32>::foo as bar3 { self.get_self() }; line 33: reuse Trait::<'static, 'static, 'static, i32>::foo::<'static, String, false>; line 48: reuse Trait::<'static, 'static, 'static, i32>::foo as bar1 { Self::get() }
- declared items: mod test_1 (line 17), trait Trait (line 18), fn foo (line 19), impl Trait<'b, 'c, 'a, T> for u8 (line 22), trait Trait2 (line 24), fn get (line 25), fn get_self (line 26), trait Trait3 (line 45), fn get (line 46), fn get_self (line 47), trait Trait4 (line 56), fn get (line 57); 199 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `foo`,
`get`, `get_self`, `get`, `get_self`, `get`, `get_self`, `get`.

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
- source size signal: 797 lines
