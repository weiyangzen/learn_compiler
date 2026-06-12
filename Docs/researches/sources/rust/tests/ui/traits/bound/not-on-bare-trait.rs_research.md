# Research: sources/rust/tests/ui/traits/bound/not-on-bare-trait.rs

## Purpose
This source is a negative diagnostic coverage case for trait bound placement, centered on `not-on-bare-trait` and bound attachment to items, generics, and cross-crate items.

## Important APIs/Data Structures
- declared items include `trait Foo`, `fn dummy`, `fn foo`, `fn bar`, `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 2 compiler error site(s).

## Dependencies
- harness directives: `edition:2015`.

## Integration Points
- This report should be read as a leaf UI test tied to bound attachment to items, generics, and cross-crate items. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `edition:2015`.
- expected diagnostics: ERROR=2, WARN=2.
- diagnostic examples: `ERROR: the size for values of type`; `WARN: trait objects without an explicit `dyn` are deprecated`; `WARN: this is accepted in the current edition`; `ERROR: the size for values of type`.
- Source size: 17 line(s); this report was generated from the listed source file only.
