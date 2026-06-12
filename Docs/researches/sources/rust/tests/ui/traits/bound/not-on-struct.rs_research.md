# Research: sources/rust/tests/ui/traits/bound/not-on-struct.rs

## Purpose
This source is a negative diagnostic coverage case for trait bound placement, centered on `not-on-struct` and bound attachment to items, generics, and cross-crate items.

## Important APIs/Data Structures
- declared items include `struct Foo`, `fn foo`, `type TypeAlias`, `struct A`, `fn a`, `fn b`, `fn c`, `fn d`, `fn e`, `fn f`, `struct Traitor`, `trait Trait`, ....

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 11 compiler error site(s).

## Dependencies
- harness directives: `edition:2015..2021`.

## Integration Points
- This report should be read as a leaf UI test tied to bound attachment to items, generics, and cross-crate items. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `edition:2015..2021`.
- expected diagnostics: ERROR=11.
- diagnostic examples: `ERROR: expected trait, found struct `Foo``; `ERROR: expected trait, found struct `Vec``; `ERROR: expected trait, found`; `ERROR: expected trait, found`; `ERROR: expected trait, found`.
- Source size: 39 line(s); this report was generated from the listed source file only.
