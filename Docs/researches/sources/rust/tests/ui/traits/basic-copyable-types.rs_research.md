# Research: sources/rust/tests/ui/traits/basic-copyable-types.rs

## Purpose
This source is a negative diagnostic coverage case for trait system behavior, centered on `basic-copyable-types` and trait selection, object safety, coercions, and associated-item checking.

## Important APIs/Data Structures
- declared items include `fn assert_copy`, `trait Dummy`, `struct MyStruct`, `struct MyNoncopyStruct`, `fn test`, `fn main`.
- notable attributes: `#[derive(Copy, Clone)]`.
- imports/crates: `use std::rc::Rc;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 11 compiler error site(s).

## Dependencies
- source imports/crates: `use std::rc::Rc;`.

## Integration Points
- This report should be read as a leaf UI test tied to trait selection, object safety, coercions, and associated-item checking. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=11.
- diagnostic examples: `ERROR: : Copy` is not satisfied`; `ERROR: : Copy` is not satisfied`; `ERROR: : Copy` is not satisfied`; `ERROR: : Copy` is not satisfied`; `ERROR: : Copy` is not satisfied`.
- Source size: 70 line(s); this report was generated from the listed source file only.
