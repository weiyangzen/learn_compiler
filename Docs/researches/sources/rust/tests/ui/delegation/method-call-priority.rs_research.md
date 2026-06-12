# Research: sources/rust/tests/ui/delegation/method-call-priority.rs

## Purpose
This UI test exercises experimental `fn_delegation` behavior for `method-call-priority`. It validates parser
support, generated delegated calls, receiver/target expressions, macro interaction, recursion handling,
renaming, or unsupported syntax diagnostics depending on the constructs in the file. Source comments add this
intent: Make sure that the generated `self.0.foo()` does not turn into the inherent method `F::foo` that has a
higher priority than methods from traits.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 27: reuse Trait1::foo { self.0 }
- declared items: trait Trait1 (line 6), fn foo (line 7), trait Trait2 (line 10), fn foo (line 11), struct F (line 14), impl Trait1 for F (line 15), impl Trait2 for F (line 16), impl F (line 18), fn foo (line 19), struct S (line 22), impl Trait1 for S (line 24), fn main (line 30)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `foo`, `foo`, `foo`, `main`.

## Dependencies
- nightly feature gates: `fn_delegation`
- crate lint/config attrs: `allow(dead_code)`

## Integration Points
- Integrated as a rustc UI test in the `delegation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ run-pass`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 33 lines
