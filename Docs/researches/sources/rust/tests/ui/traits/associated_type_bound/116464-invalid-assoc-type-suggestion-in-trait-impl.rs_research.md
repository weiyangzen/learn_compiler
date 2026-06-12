# Research: sources/rust/tests/ui/traits/associated_type_bound/116464-invalid-assoc-type-suggestion-in-trait-impl.rs

## Purpose
This source is a negative diagnostic coverage case for associated type bounds, centered on `116464-invalid-assoc-type-suggestion-in-trait-impl` and associated type bound parsing, object bounds, and projection obligations.

## Important APIs/Data Structures
- declared items include `trait Trait`, `type Assoc`, `impl <anonymous impl>`, `type Assoc`, `impl <anonymous impl>`, `fn func`, `struct Struct`, `trait AnotherTrait`, `impl <anonymous impl>`, `trait YetAnotherTrait`, `impl <anonymous impl>`, `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 9 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to associated type bound parsing, object bounds, and projection obligations. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=9.
- diagnostic examples: `ERROR: `S` is not constrained`; `ERROR: trait takes 1 generic argument but 2 generic arguments were supplied`; `ERROR: trait takes 1 generic argument but 2 generic arguments were supplied`; `ERROR: trait takes 1 generic argument but 2 generic arguments were supplied`; `ERROR: trait takes 1 generic argument but 2 generic arguments were supplied`.
- Source size: 45 line(s); this report was generated from the listed source file only.
