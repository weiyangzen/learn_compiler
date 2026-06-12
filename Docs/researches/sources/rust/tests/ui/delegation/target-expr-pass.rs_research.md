# Research: sources/rust/tests/ui/delegation/target-expr-pass.rs

## Purpose
This UI test exercises experimental `fn_delegation` behavior for `target-expr-pass`. It validates parser
support, generated delegated calls, receiver/target expressions, macro interaction, recursion handling,
renaming, or unsupported syntax diagnostics depending on the constructs in the file.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 10: reuse to_reuse::foo {{; line 25: reuse <F as Trait>::bar {
- declared items: mod to_reuse (line 5), fn foo (line 6), mod inner (line 7), trait Trait (line 16), fn bar (line 17), struct F (line 20), impl Trait for F (line 21), struct S (line 23), impl Trait for S (line 24), fn main (line 34)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `foo`, `bar`, `main`.

## Dependencies
- nightly feature gates: `fn_delegation`
- imports: `use self::to_reuse::foo`; `use self::to_reuse::{foo, inner::{self}}`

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
- expected diagnostics: 0 error markers, 3 warning markers, 0 help markers, 0 note markers
- source size signal: 36 lines
