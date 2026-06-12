# Research: sources/rust/tests/ui/traits/compare-impl-item-conflicting-lifetime-requirements.rs

## Purpose
This source is a negative diagnostic coverage case for trait system behavior, centered on `compare-impl-item-conflicting-lifetime-requirements` and trait selection, object safety, coercions, and associated-item checking.

## Important APIs/Data Structures
- declared items include `trait Project`, `type Ty`, `impl Project`, `type Ty`, `trait Trait`, `fn get`, `impl Trait`, `fn get`.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point expected-error annotations pin 3 compiler error site(s).

## Dependencies
- harness directives: `compile-flags: --crate-type=lib`.

## Integration Points
- This report should be read as a leaf UI test tied to trait selection, object safety, coercions, and associated-item checking. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `compile-flags: --crate-type=lib`.
- expected diagnostics: ERROR=3.
- diagnostic examples: `ERROR: cannot infer an appropriate lifetime for lifetime parameter 's in generic type due to conflicting re`; `ERROR: mismatched types`; `ERROR: lifetime may not live long enough`.
- Source size: 23 line(s); this report was generated from the listed source file only.
