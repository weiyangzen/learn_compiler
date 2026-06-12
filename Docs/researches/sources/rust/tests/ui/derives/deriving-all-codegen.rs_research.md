# Research: sources/rust/tests/ui/derives/deriving-all-codegen.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-all-codegen` in the `derive`
area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds,
helper attributes, or runtime correctness of derived methods. Source comments add this intent: This test
checks the code generated for all[*] the builtin derivable traits on a variety of structs and enums. It
protects against accidental changes to the generated code, and makes deliberate changes to the generated code
easier to review. [*] It excludes `Copy` in some cases, because that changes the code

## Important APIs/Data Structures
- feature gates: `derive_from`
- derive attributes: `Clone, Copy, Debug, Default, Hash, PartialEq, Eq, PartialOrd, Ord`, `Clone, Copy, Debug, Default, From, Hash, PartialEq, Eq, PartialOrd, Ord`, `PartialEq, PartialOrd`, `Clone`, `Debug, From, Hash, PartialEq, Eq, PartialOrd, Ord`, `Clone, Copy, Debug, Hash, PartialEq, Eq, PartialOrd, Ord`, `Clone, Debug, Hash, PartialEq, Eq, PartialOrd, Ord`, `Clone, Debug, Default, Hash, PartialEq, Eq, PartialOrd, Ord`
- declared items: struct Empty (line 25), struct Point (line 30), struct PackedPoint (line 39), struct TupleSingleField (line 45), struct SingleField (line 48), struct Big (line 55), struct Reorder (line 68), struct NonCopy (line 85), struct PackedNonCopy (line 91), struct ManualCopy (line 96), impl Copy for ManualCopy (line 97), struct PackedManualCopy (line 103); 22 more declarations

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `derive_from`
- imports: `use std::from::From`
- compile flags: `//@ compile-flags: -Zunpretty=expanded`
- crate lint/config attrs: `allow(dead_code)`, `allow(deprecated)`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ check-pass`; `//@ compile-flags: -Zunpretty=expanded`; `//@ edition:2021`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 237 lines
