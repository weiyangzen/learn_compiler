# Research: sources/rust/tests/ui/delegation/generics/trait-method-to-other-pass.rs

## Purpose
This UI test covers generic handling in experimental `fn_delegation` for `trait-method-to-other-pass`. The
file stresses name resolution, synthetic parameters, lifetime ribs, trait method delegation, or regression
behavior around generic substitutions.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- derive attributes: `Default`
- delegation reuse sites: line 20: reuse Trait1::foo as bar { self.get_f() }; line 21: reuse to_reuse::foo as baz;
- declared items: mod to_reuse (line 5), fn foo (line 6), trait Trait1 (line 9), fn foo (line 10), struct F (line 14), impl Trait1<T, U> for F (line 16), trait Trait2 (line 18), fn get_f (line 19), impl Trait2<u64> for F (line 24), fn main (line 26)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `foo`, `foo`, `get_f`, `main`.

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
- source size signal: 29 lines
