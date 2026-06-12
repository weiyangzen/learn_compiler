# Research: sources/rust/tests/ui/derives/coercepointee/coerce-pointee-bounds-issue-127647.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `coerce-pointee-bounds-issue-127647`
in the `coercepointee` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions,
associated types, bounds, helper attributes, or runtime correctness of derived methods. Source comments add
this intent: a reduced example from https://lore.kernel.org/all/20240402-linked-
list-v1-1-b1c59ba7ae3b@google.com/

## Important APIs/Data Structures
- feature gates: `derive_coerce_pointee`
- derive attributes: `core::marker::CoercePointee`
- declared items: struct Ptr (line 7), trait OnDrop (line 12), fn on_drop (line 13), struct Ptr2 (line 18), trait MyTrait (line 26), struct Ptr3 (line 30), struct Ptr4 (line 40), struct Ptr5 (line 47), struct Ptr5Companion (line 56), struct Ptr5Companion2 (line 57), struct Ptr6 (line 61), struct ListArc (line 69); 2 more declarations

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `derive_coerce_pointee`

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
- source size signal: 78 lines
