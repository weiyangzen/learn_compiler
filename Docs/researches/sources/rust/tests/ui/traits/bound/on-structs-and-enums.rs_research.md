# Research: sources/rust/tests/ui/traits/bound/on-structs-and-enums.rs

## Purpose
This source is a negative diagnostic coverage case for trait bound placement, centered on `on-structs-and-enums` and bound attachment to items, generics, and cross-crate items.

## Important APIs/Data Structures
- declared items include `trait Trait`, `struct Foo`, `enum Bar`, `impl <anonymous impl>`, `fn uhoh`, `struct Baz`, `enum Boo`, `struct Badness`, `enum MoreBadness`, `struct TupleLike`, `enum Enum`, `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 7 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to bound attachment to items, generics, and cross-crate items. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=7.
- diagnostic examples: `ERROR: `T: Trait` is not satisfied`; `ERROR: E0277`; `ERROR: E0277`; `ERROR: E0277`; `ERROR: E0277`.
- Source size: 43 line(s); this report was generated from the listed source file only.
