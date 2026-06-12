# Research: sources/rust/tests/ui/traits/associated_type_bound/check-trait-object-bounds-5.rs

## Purpose
This source is a negative diagnostic coverage case for associated type bounds, centered on `check-trait-object-bounds-5` and associated type bound parsing, object bounds, and projection obligations.

## Important APIs/Data Structures
- declared items include `trait Is`, `type T`, `impl <anonymous impl>`, `type T`, `trait Super`, `type V`, `trait Obj`, `type U`, `fn is_obj`, `fn f`, `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 1 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to associated type bound parsing, object bounds, and projection obligations. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: type mismatch resolving `<i32 as Is>::T == i64``.
- Source size: 27 line(s); this report was generated from the listed source file only.
