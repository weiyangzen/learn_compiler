# Research: sources/rust/tests/ui/delegation/parse.rs

## Purpose
This UI test exercises experimental `fn_delegation` behavior for `parse`. It validates parser support,
generated delegated calls, receiver/target expressions, macro interaction, recursion handling, renaming, or
unsupported syntax diagnostics depending on the constructs in the file.

## Important APIs/Data Structures
- feature gates: `decl_macro`, `fn_delegation`
- delegation reuse sites: line 6: macro_rules! reuse { {} => {} }; line 8: mod reuse {; line 15: struct reuse {; line 21: impl reuse {; line 22: reuse!();
- declared items: macro reuse (line 6), mod reuse (line 8), fn to_unsafe (line 9), fn to_pub (line 10), fn to_pub2 (line 11), mod inner (line 13), struct reuse (line 15), impl reuse (line 21), fn baz (line 25), fn main (line 41)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `decl_macro`, `fn_delegation`

## Integration Points
- Integrated as a rustc UI test in the `delegation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 41 lines
