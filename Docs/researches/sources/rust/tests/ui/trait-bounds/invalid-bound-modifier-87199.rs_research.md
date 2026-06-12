# Research: sources/rust/tests/ui/trait-bounds/invalid-bound-modifier-87199.rs

## Purpose
This source is a negative diagnostic coverage case for trait-bound diagnostics, centered on `invalid-bound-modifier-87199` and trait predicate parsing, well-formedness, selection, and diagnostic suggestions.

## Important APIs/Data Structures
- declared items include `fn arg`, `fn ref_arg`, `fn ret`, `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 5 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to trait predicate parsing, well-formedness, selection, and diagnostic suggestions. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `check-fail`.
- expected diagnostics: ERROR=5.
- diagnostic examples: `ERROR: : bound modifier `?` can only be applied to `Sized``; `ERROR: : bound modifier `?` can only be applied to `Sized``; `ERROR: : bound modifier `?` can only be applied to `Sized``; `ERROR: : bound modifier `?` can only be applied to `Sized``; `ERROR: the size for values of type `[i32]` cannot be known`.
- Source size: 22 line(s); this report was generated from the listed source file only.
