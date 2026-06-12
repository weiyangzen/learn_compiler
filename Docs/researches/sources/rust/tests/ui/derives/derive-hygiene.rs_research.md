# Research: sources/rust/tests/ui/derives/derive-hygiene.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-hygiene` in the `derive` area.
It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds, helper
attributes, or runtime correctness of derived methods. Source comments add this intent: Make sure that built-
in derives don't rely on the user not declaring certain names to work properly. Make sure that we aren't using
`self::` in paths, since it doesn't work in non-module scopes.

## Important APIs/Data Structures
- feature gates: `decl_macro`
- derive attributes: `Copy, Clone, PartialEq, Eq, PartialOrd, Ord, Debug, Hash`, `Copy, Clone, PartialEq, Eq, PartialOrd, Ord, Debug, Default, Hash`
- declared items: static f (line 11), static cmp (line 12), static other (line 13), static state (line 14), static __self_0_0 (line 15), static __self_1_0 (line 16), static __self_vi (line 17), static __arg_1_0 (line 18), static debug_trait_builder (line 19), struct isize (line 21), trait i16 (line 22), trait MethodsInDerives (line 24); 33 more declarations

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `decl_macro`
- imports: `use std::prelude::v1::test as inline`
- crate lint/config attrs: `allow(nonstandard_style)`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 121 lines
