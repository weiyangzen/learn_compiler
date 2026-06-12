# Research: sources/rust/tests/ui/delegation/self-coercion.rs

## Purpose
This UI test exercises experimental `fn_delegation` behavior for `self-coercion`. It validates parser support,
generated delegated calls, receiver/target expressions, macro interaction, recursion handling, renaming, or
unsupported syntax diagnostics depending on the constructs in the file.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 17: reuse Trait::{by_value, by_mut_ref, by_ref} { self.0 }
- declared items: trait Trait (line 5), fn by_value (line 6), fn by_mut_ref (line 7), fn by_ref (line 8), struct F (line 11), impl Trait for F (line 12), struct S (line 14), impl Trait for S (line 16), fn main (line 20)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `by_value`, `by_mut_ref`, `by_ref`, `main`.

## Dependencies
- nightly feature gates: `fn_delegation`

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
- source size signal: 25 lines
