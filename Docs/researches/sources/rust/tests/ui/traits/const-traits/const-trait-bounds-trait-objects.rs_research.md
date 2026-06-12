# Research: sources/rust/tests/ui/traits/const-traits/const-trait-bounds-trait-objects.rs

## Purpose
This source is a negative diagnostic coverage case for trait-bound diagnostics, centered on `const-trait-bounds-trait-objects` and trait predicate parsing, well-formedness, selection, and diagnostic suggestions. It enables `const_trait_impl`.

## Important APIs/Data Structures
- declared items include `trait Trait`, `fn main`, `trait NonConst`, `fn handle`, `fn take`.
- unstable features: `const_trait_impl`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 6 compiler error site(s).

## Dependencies
- harness directives: `edition: 2021`.
- feature gates: `const_trait_impl`.

## Integration Points
- This report should be read as a leaf UI test tied to trait predicate parsing, well-formedness, selection, and diagnostic suggestions. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `edition: 2021`.
- expected diagnostics: ERROR=6.
- diagnostic examples: `ERROR: const trait bounds are not allowed in trait object types`; `ERROR: `[const]` is not allowed here`; `ERROR: const trait bounds are not allowed in trait object types`; `ERROR: `const` can only be applied to `const` traits`; `ERROR: `[const]` is not allowed here`.
- Source size: 18 line(s); this report was generated from the listed source file only.
