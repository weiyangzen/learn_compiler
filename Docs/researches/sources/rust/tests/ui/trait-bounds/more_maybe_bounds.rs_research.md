# Research: sources/rust/tests/ui/trait-bounds/more_maybe_bounds.rs

## Purpose
This source is a negative diagnostic coverage case for trait-bound diagnostics, centered on `more-maybe-bounds` and trait predicate parsing, well-formedness, selection, and diagnostic suggestions. It enables `auto_traits, more_maybe_bounds, negative_impls`.

## Important APIs/Data Structures
- declared items include `trait Trait1`, `trait Trait3`, `trait Trait4`, `fn foo`, `fn bar`, `fn baz`, `struct S1`, `impl <anonymous impl>`, `fn f`, `trait Trait5`, `struct S2`, `struct S`, ....
- unstable features: `auto_traits`, `more_maybe_bounds`, `negative_impls`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 13 compiler error site(s).

## Dependencies
- feature gates: `auto_traits`, `more_maybe_bounds`, `negative_impls`.

## Integration Points
- This report should be read as a leaf UI test tied to trait predicate parsing, well-formedness, selection, and diagnostic suggestions. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=13.
- diagnostic examples: `ERROR: bound modifier `?` can only be applied to default traits`; `ERROR: bound modifier `?` can only be applied to default traits`; `ERROR: bound modifier `?` can only be applied to default traits`; `ERROR: bound modifier `?` can only be applied to default traits`; `ERROR: bound modifier `?` can only be applied to default traits`.
- Source size: 47 line(s); this report was generated from the listed source file only.
