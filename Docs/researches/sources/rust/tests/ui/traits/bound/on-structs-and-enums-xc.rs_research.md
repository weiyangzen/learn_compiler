# Research: sources/rust/tests/ui/traits/bound/on-structs-and-enums-xc.rs

## Purpose
This source is a negative diagnostic coverage case for trait bound placement, centered on `on-structs-and-enums-xc` and bound attachment to items, generics, and cross-crate items.

## Important APIs/Data Structures
- declared items include `fn explode`, `fn kaboom`, `fn main`.
- imports/crates: `extern crate on_structs_and_enums_xc;`, `use on_structs_and_enums_xc::{Bar, Foo, Trait};`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 2 compiler error site(s).

## Dependencies
- harness directives: `aux-build:on_structs_and_enums_xc.rs`.
- source imports/crates: `extern crate on_structs_and_enums_xc;`; `use on_structs_and_enums_xc::{Bar, Foo, Trait};`.

## Integration Points
- This report should be read as a leaf UI test tied to bound attachment to items, generics, and cross-crate items. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- auxiliary crate build order and crate metadata must remain aligned with the main test.

## Test/Build Signals
- UI directives/signals: `aux-build:on_structs_and_enums_xc.rs`.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: E0277`; `ERROR: E0277`.
- Source size: 14 line(s); this report was generated from the listed source file only.
