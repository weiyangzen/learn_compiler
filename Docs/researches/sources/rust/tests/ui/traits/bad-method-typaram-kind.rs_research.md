# Research: sources/rust/tests/ui/traits/bad-method-typaram-kind.rs

## Purpose
This source is a negative diagnostic coverage case for trait system behavior, centered on `bad-method-typaram-kind` and trait selection, object safety, coercions, and associated-item checking.

## Important APIs/Data Structures
- declared items include `fn foo`, `trait Bar`, `fn bar`, `impl Bar`, `fn bar`, `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 1 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to trait selection, object safety, coercions, and associated-item checking. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: `T` cannot be sent between threads safely`.
- Source size: 14 line(s); this report was generated from the listed source file only.
