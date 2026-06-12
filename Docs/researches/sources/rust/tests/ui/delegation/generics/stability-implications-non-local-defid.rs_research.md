# Research: sources/rust/tests/ui/delegation/generics/stability-implications-non-local-defid.rs

## Purpose
This UI test covers generic handling in experimental `fn_delegation` for `stability-implications-non-local-
defid`. The file stresses name resolution, synthetic parameters, lifetime ribs, trait method delegation, or
regression behavior around generic substitutions.

## Important APIs/Data Structures
- feature gates: `fn_delegation`, `staged_api`
- delegation reuse sites: line 16: reuse Iterator::{next, fold} { self.inner }
- declared items: mod m (line 7), struct W (line 9), impl B> Iterator for W<I, F> (line 14), type Item (line 15), fn main (line 20)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `fn_delegation`, `staged_api`

## Integration Points
- Integrated as a rustc UI test in the `delegation generics` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 20 lines
