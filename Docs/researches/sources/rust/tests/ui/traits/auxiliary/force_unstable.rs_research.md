# Research: sources/rust/tests/ui/traits/auxiliary/force_unstable.rs

## Purpose
This source is a UI harness coverage case for trait system behavior, centered on `force-unstable` and trait selection, object safety, coercions, and associated-item checking.

## Important APIs/Data Structures
- declared items include `trait ForeignTrait`.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point.

## Dependencies
- harness directives: `edition: 2024`; `compile-flags: -Zforce-unstable-if-unmarked`.

## Integration Points
- This report should be read as a leaf UI test tied to trait selection, object safety, coercions, and associated-item checking. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `edition: 2024`; `compile-flags: -Zforce-unstable-if-unmarked`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 7 line(s); this report was generated from the listed source file only.
