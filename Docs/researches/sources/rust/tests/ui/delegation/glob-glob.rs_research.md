# Research: sources/rust/tests/ui/delegation/glob-glob.rs

## Purpose
This UI test covers glob-style `reuse` in experimental `fn_delegation` for `glob-glob`. It verifies how a
reuse glob expands against traits, impls, paths, conflicts, overrides, and invalid non-function or non-impl
targets.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 27: reuse inner::TraitFoo::*;; line 28: reuse inner::TraitBar::*;
- declared items: mod inner (line 5), trait TraitFoo (line 6), fn foo (line 7), trait TraitBar (line 9), fn bar (line 10), impl TraitFoo for u8 (line 13), fn foo (line 14), impl TraitBar for u8 (line 16), fn bar (line 17), trait Trait (line 21), fn foo (line 22), fn bar (line 23); 2 more declarations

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
- source size signal: 35 lines
