# Research: sources/rust/tests/ui/delegation/generics/self-rename.rs

## Purpose
This UI test covers generic handling in experimental `fn_delegation` for `self-rename`. The file stresses name
resolution, synthetic parameters, lifetime ribs, trait method delegation, or regression behavior around
generic substitutions.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 14: reuse Trait::foo;; line 15: reuse Trait::<'static, (), true>::foo::<true, (), ()> as bar;; line 17: reuse foo as foo2;; line 18: reuse bar as bar2;; line 21: reuse foo2 as foo3;
- declared items: trait Trait (line 5), fn foo (line 6), struct X (line 11), impl Trait<'a, A, B> for X (line 12), trait Trait2 (line 20), impl Trait2 for () (line 25), fn main (line 30)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `foo`, `main`.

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
- source size signal: 45 lines
