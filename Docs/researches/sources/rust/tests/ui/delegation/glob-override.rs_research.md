# Research: sources/rust/tests/ui/delegation/glob-override.rs

## Purpose
This UI test covers glob-style `reuse` in experimental `fn_delegation` for `glob-override`. It verifies how a
reuse glob expands against traits, impls, paths, conflicts, overrides, and invalid non-function or non-impl
targets.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 19: reuse Trait::* { &self.0 }; line 24: reuse Trait::* { &self.0 }; line 25: reuse Trait::bar { &self.0 }
- declared items: trait Trait (line 5), fn foo (line 6), fn bar (line 7), impl Trait for u8 (line 10), fn foo (line 11), fn bar (line 12), struct S (line 15), struct Z (line 16), impl Trait for S (line 18), fn bar (line 20), impl Trait for Z (line 23), fn main (line 28)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `fn_delegation`

## Integration Points
- Integrated as a rustc UI test in the `delegation glob reuse` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 36 lines
